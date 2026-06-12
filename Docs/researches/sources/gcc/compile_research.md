# Research: sources/gcc/compile

## Purpose
`sources/gcc/compile` is the Automake `compile` wrapper script used when a compiler cannot handle `-c -o` together. It normalizes compiler invocations, especially for Microsoft `cl`, and renames the produced object file into the requested output path.

## Important APIs/data structures
Important shell functions are `func_file_conv`, `func_cl_dashL`, `func_cl_dashl`, and `func_cl_wrapper`. Key state variables are `file_conv`, `lib_path`, `linker_opts`, `ofile`, `cfile`, `cofile`, and `lockdir`. The script also exposes `--help` and `--version`.

## Control flow
The script first handles help/version and special-cases `cl` or `cl.exe`, where `func_cl_wrapper` rewrites `-o`, `-I`, `-L`, `-l`, linker flags, and source-file arguments into MSVC-compatible options before `exec`. For ordinary compilers it scans arguments, strips `-o <object>` only when the destination is an object file, captures the input `.c` file, and falls back to plain `exec` if this is not a compile-with-output case. When wrapping is needed, it predicts the compiler's default object filename, creates a lock directory to serialize conflicting parallel builds, runs the compiler, moves the generated object or `.obj` to the requested name, and removes the lock.

## Dependencies
The script depends on POSIX shell features, `sed`, `uname`, `mkdir`, `mv`, and optionally `cmd`, `cygpath`, or `winepath` for Windows-style path conversion.

## Integration points
This wrapper is typically invoked by generated makefiles rather than by users directly. It sits between Automake rules and the real compiler driver.

## Risks
The object-name prediction assumes C-source compilation and conventional suffix behavior. There is an acknowledged race window between `mkdir` and `trap`. Platform-specific path conversion and `cl` library lookup behavior can also drift from the actual compiler environment.

## Test/build signals
Signals include `compile --help`, successful handling of a normal `cc -c foo.c -o foo.o` flow, successful `cl` rewrites, and correct lock-directory cleanup under parallel invocations or signal interruption.
