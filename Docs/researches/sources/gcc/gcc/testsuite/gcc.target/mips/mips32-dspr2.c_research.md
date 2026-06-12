# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips32-dspr2.c

## Purpose
Runtime-check a broad set of DSP R2 builtins, including saturating arithmetic, compare masks, accumulator math, and packing operations.

## Important APIs/Data Structures
Type aliases: `signed char v4q7 __attribute__ ((vector_size(4)))`, `signed char v4i8 __attribute__ ((vector_size(4)))`, `short v2q15 __attribute__ ((vector_size(4)))`.
Target builtins: `__builtin_mips_absq_s_qb`, `__builtin_mips_addu_ph`, `__builtin_mips_addu_s_ph`, `__builtin_mips_adduh_qb`, `__builtin_mips_adduh_r_qb`, `__builtin_mips_append`, `__builtin_mips_balign`, `__builtin_mips_wrdsp`. (representative subset of 51 builtins used)
Defined entry points/helpers: `main`, `test_MIPS_DSPR2`.
Global state or fixtures: `q31`, `i32`, `ui32`, `a64`, `little_endian`.

## Control Flow
The runtime `main`/test driver builds specific input cases, invokes wrappers around builtins or optimized code paths, and aborts on the first unexpected value. Several cases iterate through many helper functions to cover a whole predicate family rather than a single builtin.

## Dependencies
No local headers are included; the file depends on GCC builtins, attributes, and DejaGnu directives more than on C library structure.
Uses `abort` as the failure signal.
Target/ABI dependency is explicit in `dg-options`: `-mdspr2`.

## Integration Points
Integration is primarily with GCC target hooks and the DejaGnu harness rather than with other source files.
The effective target contract is encoded in the dg options: `-mdspr2`.

## Risks
- Expected values depend on lane numbering and endianness, so backend or ABI changes that reinterpret upper/lower lanes can flip results without changing source logic.
- Runtime coverage aborts on the first mismatch, which is good for pinpointing regressions but means one failing case can hide later coverage in the same file.

## Test/Build Signals
- DejaGnu directives present: dg-do run ; dg-options "-mdspr2" .
- This is a runtime test: success is reaching normal process termination without `abort`.
