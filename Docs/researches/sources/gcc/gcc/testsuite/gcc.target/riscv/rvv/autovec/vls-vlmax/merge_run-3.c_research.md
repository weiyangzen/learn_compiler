# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/merge_run-3.c

## Purpose
Runtime validation for the vector interleave/merge tests. It ensures the included `merge-*.c` workers actually alternate lanes from the two input vectors as encoded by their shuffle masks.

## Important APIs/Data Structures
The file includes `merge-3.c` and uses its vector typedefs and `merge<n>` workers. Validation is explicit `__builtin_abort` on expected interleaved vectors.

## Control Flow
For each worker, `main` builds two vectors with easy-to-distinguish values, calls the interleave helper, and then checks that every even lane comes from the first input and every odd lane comes from the second input.

## Dependencies
Headers/includes: `merge-3.c`. Key test options: `-O3 -mrvv-vector-bits=zvl`.

## Integration Points
By including the compile-test implementation directly, the run harness guarantees that semantic coverage tracks the exact source pattern used for the assembly scan.

## Risks
These files are verbose and manually synchronized with the included merge source. Any change to vector typedef names, function numbering, or mask width must be mirrored here.

## Test/Build Signals
Test mode is `unspecified`. DejaGnu options: `-O3 -mrvv-vector-bits=zvl`. Scan/build signals: No explicit dg-final scan appears in the file.
