# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips-3d-7.c

## Purpose
Runtime-check scalar double-precision absolute-compare MIPS-3D builtins over normal values and, when allowed, NaNs.

## Important APIs/Data Structures
Target builtins: `__builtin_mips_cabs_eq_d`, `__builtin_mips_cabs_f_d`, `__builtin_mips_cabs_un_d`, `__builtin_mips_cabs_ueq_d`, `__builtin_mips_cabs_olt_d`, `__builtin_mips_cabs_ult_d`, `__builtin_mips_cabs_ole_d`, `__builtin_mips_cabs_ule_d`. (representative subset of 16 builtins used)
Defined entry points/helpers: `main`, `test0`, `test1`, `test2`, `test3`, `test4`, `test5`, `test6`, ....

## Control Flow
The runtime `main`/test driver builds specific input cases, invokes wrappers around builtins or optimized code paths, and aborts on the first unexpected value. Several cases iterate through many helper functions to cover a whole predicate family rather than a single builtin.

## Dependencies
Headers: `stdlib.h`, `stdio.h`.
Uses `abort` as the failure signal and `exit` for success termination.
Target/ABI dependency is explicit in `dg-options`: `-mips3d forbid_cpu=octeon.* (REQUIRES_STDLIB)`.

## Integration Points
Integration is mostly through standard runtime headers and the GCC target-builtin surface rather than local project code.
The effective target contract is encoded in the dg options: `-mips3d forbid_cpu=octeon.* (REQUIRES_STDLIB)`.

## Risks
- Math-mode flags are part of the contract; different NaN/finite-math assumptions would legitimately change folding and instruction selection.
- Runtime coverage aborts on the first mismatch, which is good for pinpointing regressions but means one failing case can hide later coverage in the same file.

## Test/Build Signals
- DejaGnu directives present: dg-do run ; dg-options "-mips3d forbid_cpu=octeon.* (REQUIRES_STDLIB)" .
- This is a runtime test: success is reaching normal process termination without `abort`.
