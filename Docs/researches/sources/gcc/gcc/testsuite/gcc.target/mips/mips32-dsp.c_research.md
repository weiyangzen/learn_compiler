# Research: sources/gcc/gcc/testsuite/gcc.target/mips/mips32-dsp.c

## Purpose
Exercise a wide surface of MIPS32 DSP builtins and simultaneously require the backend to emit the expected instruction set coverage.

## Important APIs/Data Structures
Type aliases: `signed char v4i8 __attribute__ ((vector_size(4)))`, `short v2q15 __attribute__ ((vector_size(4)))`, `int q31`.
Target builtins: `__builtin_mips_addq_ph`, `__builtin_mips_addu_qb`, `__builtin_mips_subq_ph`, `__builtin_mips_subu_qb`, `__builtin_mips_addq_s_ph`, `__builtin_mips_addq_s_w`, `__builtin_mips_addu_s_qb`, `__builtin_mips_subq_s_ph`. (representative subset of 92 builtins used)
Defined entry points/helpers: `main`, `add_v2q15`, `add_v4i8`, `sub_v2q15`, `sub_v4i8`, `test_MIPS_DSP`.
Global state or fixtures: `q31`, `i32`, `ui32`, `a64`, `array`, `little_endian`.

## Control Flow
The runtime `main`/test driver builds specific input cases, invokes wrappers around builtins or optimized code paths, and aborts on the first unexpected value. Several cases iterate through many helper functions to cover a whole predicate family rather than a single builtin.

## Dependencies
Headers: `stdlib.h`, `stdio.h`.
Uses `abort` as the failure signal and `exit` for success termination.
Target/ABI dependency is explicit in `dg-options`: `-mgp32 -mdsp (REQUIRES_STDLIB)`.

## Integration Points
Integration is mostly through standard runtime headers and the GCC target-builtin surface rather than local project code.
The effective target contract is encoded in the dg options: `-mgp32 -mdsp (REQUIRES_STDLIB)`.

## Risks
- Expected values depend on lane numbering and endianness, so backend or ABI changes that reinterpret upper/lower lanes can flip results without changing source logic.

## Test/Build Signals
- DejaGnu directives present: dg-do compile ; dg-options "-mgp32 -mdsp (REQUIRES_STDLIB)" .
- This is primarily a compile/codegen test: acceptance depends on assembly scans or expected diagnostics rather than program execution.
- Key assembly signal(s): `\taddq.ph\t`, `\taddq_s.ph\t`, `\taddq_s.w\t`, `\taddu.qb\t`, `\taddu_s.qb\t`, ....
