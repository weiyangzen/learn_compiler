# Research: sources/cmake/Modules/Compiler/XL-Fortran/cpp

## Purpose
This shell wrapper bridges XL Fortran's preprocessing expectations with a real C preprocessor executable. It creates the output file the compiler wants to see, parses wrapper-specific options, and then delegates to the real `cpp`.

## Important APIs/Data Structures
The script uses positional arguments for the source path and compiler-expected output path, then consumes a small option protocol built around `--cpp` and `--out`. Internal state is held in shell variables `src`, `out`, `cpp`, and `opts`. `printf %q` is used to shell-escape user-supplied values before `eval` executes the final command.

## Control Flow
The script records the first argument as the source file and the second as the expected output file, immediately creates that output file so the compiler's syntax check path is satisfied, then loops through the remaining arguments. It peels off `--cpp` to override the preprocessor binary, `--out` to override the wrapper's own output target, and accumulates everything else into `opts`. The final step is `eval "exec $cpp $src $out $opts"`, replacing the shell with the real preprocessor process.

## Dependencies
The wrapper depends on `/usr/bin/env bash`, a reachable `cpp` executable unless overridden, and a caller that follows the expected argument contract. It is invoked from `XL-Fortran.cmake` through the `CMAKE_Fortran_PREPROCESS_SOURCE` rule.

## Integration Points
This file is not a standalone project tool; it is embedded in CMake-generated Fortran preprocessing commands for XL. The `-WF,--cpp,...,--out,...` arrangement in the CMake module is tailored to this script's option parser.

## Risks
The script uses `eval`, so its correctness depends on the `printf %q` escaping strategy remaining valid for all incoming arguments. It assumes the delegated preprocessor accepts `src out opts` ordering, which is unusual and therefore tightly coupled to the configured `CMAKE_Fortran_XL_CPP` tool. If `bash` is unavailable or the wrapper is run on a non-POSIX environment, preprocessing will fail.

## Test/Build Signals
Successful builds should leave the requested output file present before preprocessing finishes and should show the real preprocessor process instead of the wrapper persisting. Failures are likely to manifest as preprocessing-stage command errors rather than CMake configuration errors.
