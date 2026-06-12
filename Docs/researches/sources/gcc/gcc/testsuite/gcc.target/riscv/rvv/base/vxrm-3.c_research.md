# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/vxrm-3.c

## Purpose
Negative front-end coverage for VXRM immediate operands. The file intentionally passes a non-constant or out-of-range VXRM argument so the intrinsic checker emits the expected diagnostic.

## Important APIs/Data Structures
- Intrinsics/macros: __riscv_vle32_v_i32m1, __riscv_vle32_v_i32m1_tu, __riscv_vaadd_vx_i32m1, __riscv_vse32_v_i32m1

## Control Flow
The file is a single failing intrinsic call wrapped in minimal load/store scaffolding so the front end reaches the VXRM argument checker. Control flow is straight-line; success is a diagnostic, not a generated program.

## Dependencies
- Headers: riscv_vector.h
- DejaGnu mode: compile }
- Primary compile options: -march=rv64gcv -mabi=lp64d -O3

## Integration Points
- Exercises the `riscv_vector.h` intrinsic API surface, so it touches both front-end builtin registration and backend expanders/patterns.
- For negative cases, integration is with front-end argument/type validation rather than assembly output; the expected result is a diagnostic at compile time.

## Risks
- CSR state tracking bugs can be subtle: over-hoisting changes semantics, while under-hoisting bloats code and may hide scheduler or call-clobber issues.
- Because diagnostics are matched by text, wording or checker changes can fail the test even when the underlying validation still exists.

## Test/Build Signals
Compile mode: compile }. Target/options: -march=rv64gcv -mabi=lp64d -O3. Expected diagnostics: passing 10 to argument 3 of '__riscv_vaadd_vx_i32m1', which expects a value in the range \[0, 3\].
