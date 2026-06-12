# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/cmpmem-2.c

## Purpose
This compile test covers `__builtin_memcmp` expansion on RISC-V with RVV enabled. It checks when GCC keeps trivial lengths scalar, when it falls back to `memcmp`, and when it inlines vectorized compare sequences with the expected LMUL choice.

## Important APIs/data structures
Primary RVV entry points: `__riscv_v_min_vlen`. Compiler builtins under test: `__builtin_memset`, `__builtin_memcmp`. Defined functions: `__builtin_memcmp`, `main`. Macro generators: `MIN_VECTOR_BYTES`.

## Control flow
The file defines 2 top-level function(s): `__builtin_memcmp`, `main`. Control flow is mostly straight-line: each helper performs one intrinsic call or a short intrinsic sequence and returns, which keeps the instruction-selection signal isolated. The file also contains 3 conditional check(s), typically for runtime validation or abort-on-mismatch behavior. A `main` function drives end-to-end execution, initializes sample values, and aborts on observable mismatches.

## Dependencies
Headers: `<stdlib.h>`. Build options pin the target configuration to `-O2 -mrvv-max-lmul=dynamic`. The DejaGnu action is `run target riscv_v`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. These files also touch GCC middle-end builtin expansion for string operations, so changes in generic builtin lowering can break them even when RVV instruction patterns stay unchanged. Runtime cases additionally depend on simulator or hardware execution for the selected RVV target, so they validate observable behavior rather than only assembler text.

## Risks
These tests are sensitive to heuristics such as length thresholds, LMUL selection, alignment assumptions, and libcall-vs-inline policy, so backend or middle-end tuning can change the expected sequence.

## Test/build signals
Mode: `run target riscv_v`. Command-line options: `-O2 -mrvv-max-lmul=dynamic`.
