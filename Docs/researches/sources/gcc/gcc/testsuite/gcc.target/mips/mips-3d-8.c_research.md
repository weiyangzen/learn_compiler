# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips-3d-8.c

## Purpose
Runtime-check paired-single conditional-move builtins driven by absolute comparison predicates.

## Important APIs/Data Structures
Type aliases: `float v2sf __attribute__((vector_size(8)))`.
Target builtins: `__builtin_mips_movt_cabs_eq_ps`, `__builtin_mips_all_c_eq_ps`, `__builtin_mips_movf_cabs_eq_ps`, `__builtin_mips_movt_cabs_f_ps`, `__builtin_mips_movf_cabs_f_ps`, `__builtin_mips_movt_cabs_un_ps`, `__builtin_mips_movf_cabs_un_ps`, `__builtin_mips_movt_cabs_ueq_ps`. (representative subset of 33 builtins used)
Defined entry points/helpers: `main`, `test0`, `test1`, `test2`, `test3`, `test4`, `test5`, `test6`, ....
Global state or fixtures: `qnan`.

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
