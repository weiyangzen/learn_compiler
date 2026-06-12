# Research: sources/gcc/libgcc/gen-fixed.sh

## Purpose
`gen-fixed.sh` is the build-time generator that enumerates fixed-point helper names, labels, source modes, and destination modes for libgcc’s fixed-point runtime. It turns a compact description of supported mode families into lists consumed by make.

## Important APIs/data structures
- Mode lists: `fixed_sfract_modes`, `fixed_ufract_modes`, `fixed_fract_modes`, `fixed_signed_modes`, and `fixed_unsigned_modes`.
- Function name families: `fixed_func_names`, `fixed_sfunc_names`, and `fixed_ufunc_names`.
- Helper function `emit()` prints one field chosen by the caller: `labels`, `funcs`, `modes`, `from`, or `to`.

## Control flow
- The script takes two arguments: a category (`arith` or `conv`) and an output field selector.
- In `arith` mode it iterates over arithmetic helper base names and all compatible signed/unsigned fixed-point mode sets, emitting one line per helper/mode combination.
- In `conv` mode it iterates over legal source and destination combinations for fixed-point, signed integer, unsigned integer, and selected floating conversions, skipping identity conversions inside `emit()`.

## Dependencies
- Pure POSIX shell script with `case`, `for`, and `echo`; no external tools are required.
- Assumes the caller understands the emitted line ordering and will keep parallel outputs synchronized.

## Integration points
- `libgcc/Makefile.in` invokes this script multiple times to build aligned lists of object names, labels, source modes, and destination modes.
- `fixed-obj.mk` then consumes those synchronized lists to compile `fixed-bit.c` with the right `-D` selectors.

## Risks
- The correctness of downstream object generation depends on the ordering staying identical across all selector invocations.
- The mode tables are hand-maintained; adding a new fixed-point mode or conversion family requires updating multiple lists consistently.
- Output is unquoted and space-separated by `echo`, so unusual mode tokens would be fragile, though current tokens are simple.

## Test/build signals
- Easy validation is diffing paired outputs to confirm list lengths and ordering match expected helper counts.
- Build integration signals include expected fixed-point object-file names appearing in generated make variables.
- Failures usually manifest as missing helper symbols or mismatched mode labels rather than direct shell errors.
