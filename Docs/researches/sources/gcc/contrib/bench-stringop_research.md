# Research: sources/gcc/contrib/bench-stringop

## Purpose
Shell benchmark driver for comparing GCC string operation expansion strategies for `memcpy` and `memset` across many transfer sizes. It compiles tiny generated programs with different `-mstringop-strategy` and profile-guided options, times the resulting binaries, and prints comparison rows.

## Important APIs/data structures
- Shell functions: `test`, `test2`, `testrow`, `test_all_sizes`.
- Environment and positional inputs: mode (`32` or `64`), memory-copy count, compiler command line, `STRINGOP`, `memsize`, and `type`.
- Temporary accumulator file `/tmp/accum` used to record timings and compute the best variant per row.

## Control flow
The script validates the requested mode, records `memsize`, and builds a compiler command line from the remaining arguments. It then runs four benchmark passes: unaligned `memcpy`, aligned `memcpy`, unaligned `memset`, and aligned `memset`.

For each block size in a fixed descending list, `testrow` compiles and times variants such as `libcall`, `rep_byte`, `rep_4byte`, `rep_8byte` on 64-bit, loop, unrolled loop, vector loop, `byte_loop`, a profile-use build, and `-minline-stringops-dynamically`. It prints elapsed time columns and the best recorded entry from `/tmp/accum`.

## Dependencies
- Bash, a C compiler passed as `$1` in `test`, optional `clang` in `test2`, `/usr/bin/time`, and the runtime ability to execute generated `a.out`.
- GCC target options for x86 stringop strategies and optional profiling support.

## Integration points
- Intended for tuning or comparing GCC x86 string-operation lowering behavior.
- Consumes an external compiler command such as `./xgcc -B ./ -march=...`, so it is often run from a GCC build tree.
- Produces ad hoc performance tables rather than machine-readable metrics.

## Risks
- Overwrites `a.out` and writes to global `/tmp/accum`, making concurrent runs interfere with each other.
- Uses fixed-size generated arrays and large iteration counts, so benchmark duration and memory pressure depend heavily on user-supplied `memsize`.
- Minimal error handling means compiler failures or runtime failures can produce misleading timing output.

## Test/build signals
- Successful runs emit headers followed by one timing row per tested block size.
- Existence of a populated `/tmp/accum` and non-empty elapsed-time columns indicates that generated programs compiled and ran.
- Regressions are comparative rather than pass/fail: slower columns or changed “BEST” winners are the meaningful signal.
