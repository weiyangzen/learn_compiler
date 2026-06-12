# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips-3d-9.c

## Purpose
Compare scalar and paired-single implementations of a small matrix multiply to ensure the MIPS-3D vectorized forms preserve results.

## Important APIs/Data Structures
Type aliases: `float v2sf __attribute__((vector_size(8)))`.
Target builtins: `__builtin_mips_addr_ps`, `__builtin_mips_cvt_s_pl`, `__builtin_mips_cvt_s_pu`.
Defined entry points/helpers: `main`, `matrix_multiply1`, `matrix_multiply2`, `matrix_multiply3`, `matrix_multiply4`.
Global state or fixtures: `a`, `b`, `c`, `d`, `e`, `f`.

## Control Flow
The program computes a scalar reference in `matrix_multiply1`, then runs three increasingly optimized paired-single versions and compares each result array against the reference before exiting.

## Dependencies
Headers: `stdlib.h`, `stdio.h`.
Uses `abort` as the failure signal and `exit` for success termination.
Target/ABI dependency is explicit in `dg-options`: `-mips3d forbid_cpu=octeon.* (REQUIRES_STDLIB)`.

## Integration Points
Integration is mostly through standard runtime headers and the GCC target-builtin surface rather than local project code.
The effective target contract is encoded in the dg options: `-mips3d forbid_cpu=octeon.* (REQUIRES_STDLIB)`.

## Risks
- Runtime coverage aborts on the first mismatch, which is good for pinpointing regressions but means one failing case can hide later coverage in the same file.

## Test/Build Signals
- DejaGnu directives present: dg-do run ; dg-options "-mips3d forbid_cpu=octeon.* (REQUIRES_STDLIB)" .
- This is a runtime test: success is reaching normal process termination without `abort`.
