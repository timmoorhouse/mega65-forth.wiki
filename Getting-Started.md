
If you're new to forth, [this](https://win32forth.sourceforge.net/doc/Forth_Primer.pdf) might help getting started.  Most things from that guide are implemented, with the exceptions of `TIB` (an obsolete word) and the `[IF]`/`[ELSE]`/`[THEN]` conditional compilation features (those should be implemented soon but are not available yet).  Forth is quite different from most other programming languages, so it might take a while to get used to.

On the disk you'll find three separate programs:
- forth-complete
- forth-skeletal
- forth-minimal

You almost certainly want to start by using `forth-complete`.  This version has everything I've written so far included and still has a reasonable amount of space left over for programs you write.  Eventually, you may want to look at `forth-minimal` - it's intended to be a version with most of the optional things disabled that will leave you the most room for your programs.  The `forth-skeletal` includes only the builtin words and is intended primarly for use in bootstrapping the forth environment.  As much of forth is written in forth, we need a bare bones forth environment capable of compiling the rest of forth and `forth-skeletal` is exactly that.

If you want to see what parts of forth are currently supported, [check here](https://github.com/timmoorhouse/mega65-forth#status).

## Writing Programs

At the moment, you've got two options for writing programs:
- Define words by typing them in.
- Placing your code into a file on the disk by some external means and then reading in that code using a command like `include filename`.

I've been using a text editor (Visual Studio Code in my case) and then adding the files to the disk using the following commands (using utilities included with VICE):
```
petcat -text -w10 -o tmp/filename -- filename
c1541 mega65-forth.d81 -write tmp/filename filename,s
```
I'm sure there are lots of equivalent ways to do this.  The `petcat` does some ASCII to PETSCII conversions and `c1541` adds the file to the disk image.

If you create a file on the disk called `autoboot.f`, that file will be automatically read in as forth starts. (TODO on the dev branch there is an `AUTOBOOT` deferred you can set to do `include autoboot.f` or whatever you prefer)

There are two major missing features right now that would make the processing of writing Forth programs more convenient:
- So far, there is no text editor built in to the Forth environment.  This is planned, but has not yet been written.  At the moment, files on disk containing forth source code can only be created using external means like those described above.
- As you define new words, or redefine existing definitions (whether by typing them in or including files that define them), you will keep adding to the dictionary.  At the moment, there is no mechanism to remove words from the dictionary except by exiting and loading a fresh (or previously saved) environment.  There is a standard Forth way of doing this (using `MARKER`) but that has not yet been implemented.

## Saving Your Work

You can save the current state of the dictionary, including any words you have defined, using the command `savesystem filename,p,w`.  This will create a new PRG file on the disk that can be loaded from the BASIC prompt.  (Eventually the `,p,w` suffix should not be necessary, but it's required at the moment).

## Random Tips

- At the BASIC prompt, if you switch to `FONT A` and go to lower case, `TYPE "filename"` will show forth source on the disk correctly.

- (JUST ON THE DEV BRANCH SO FAR) There is a `AUTOBOOT` deferred word that is executed at startup.  
You can change it to whatever you want (`:noname include autoboot.f ; is autoboot` maybe?), do a `SAVESYSTEM` and then
whenever you load that image, your command will be run.

## Files on the Disk (currently applies to the dev branch only)

On the disk image, you'll find a number of files:

`forth-complete` is intended as the default forth environment.  Load it, run it, have fun.

`forth-minimal` is a stripped down forth environment with a number of optional features disabled to save memory.  If you're writing a large program, at some point it might be worth your while looking at basing it on this as a starting point instead of the complete image.

`forth-skeletal` is only intended for use in creating the complete and minimal images.  It includes builtin words plus an embedded copy of `bootstrap1.f`.  On startup it will compile `bootstrap1.f` from memory, read and compile `bootstrap2.f` from disk and write the `forth-complete` and `forth-minimal` images.

`bootstrap1.f` and `bootstrap2.f` are the Forth source used to bootstrap the Forth dictionary.  `bootstrap1.f` is never actually read from disk (it's embedded into `forth-skeletal` and parsed from memory) but is included on the disk so you can see the whole process.  It contains the source for words necessary for reading disk files and little else.

The `d-*.f` files (`d-core.f`, etc) contain the implementation of various wordsets of the standard dictionary.

The `t-*.f` files (`t-core.f`, etc) contain tests for the dictionary taken from [the test suite](https://github.com/gerryjackson/forth2012-test-suite).  To run all of the tests, `INCLUDE test`.

`benchmark.f` contains a bit of benchmarking code.  Currently this include `BENCHMARK ( xt -- )` word which executes the provided xt and outputs the time in microseconds (doing something very similar to reporting the difference in `TI` values before and after running some BASIC code).  The `BM1` word runs some (intentionally) very naive code to calculate the 25th fibonacci number and is useful for checking the inner interpreter performance.  More benchmarks should be added eventually.  Note that this case overflows so the result isn't correct, but we really only care about the timing.  We'll likely clean up the benchmark naming once we get some more implemented.



