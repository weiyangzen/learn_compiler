# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips-ps-1.c

## Purpose
Runtime-check basic paired-single arithmetic, data movement, and conditionally-selected vector results written in ordinary C plus a few explicit builtins.

## Important APIs/Data Structures
Type aliases: `float v2sf __attribute__ ((vector_size (8)))`.
Target builtins: `__builtin_mips_upper_c_eq_ps`, `__builtin_mips_lower_c_eq_ps`, `__builtin_mips_movt_c_eq_ps`, `__builtin_mips_movf_c_eq_ps`.
Defined entry points/helpers: `init`, `move`, `load`, `store`, `add`, `sub`, `neg`, `mul`, ....
Global state or fixtures: `A`.

## Control Flow
The runtime `main`/test driver builds specific input cases, invokes wrappers around builtins or optimized code paths, and aborts on the first unexpected value. Several cases iterate through many helper functions to cover a whole predicate family rather than a single builtin.

## Dependencies
Headers: `stdlib.h`, `stdio.h`.
Uses `abort` as the failure signal and `exit` for success termination.
Target/ABI dependency is explicit in `dg-options`: `-mpaired-single forbid_cpu=octeon.* (REQUIRES_STDLIB)`.

## Integration Points
Integration is mostly through standard runtime headers and the GCC target-builtin surface rather than local project code.
The effective target contract is encoded in the dg options: `-mpaired-single forbid_cpu=octeon.* (REQUIRES_STDLIB)`.

## Risks
- Runtime coverage aborts on the first mismatch, which is good for pinpointing regressions but means one failing case can hide later coverage in the same file.

## Test/Build Signals
- DejaGnu directives present: dg-do run ; dg-options "-mpaired-single forbid_cpu=octeon.* (REQUIRES_STDLIB)" .
- This is a runtime test: success is reaching normal process termination without `abort`.
