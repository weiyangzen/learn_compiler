# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-shift-sameimm-vec.c

## Purpose
This assemble-only test verifies how LASX vector shift builtins handle oversized per-lane shift counts supplied through vectors. It checks that the compiler normalizes the effective immediate to the lane-width-specific boundary values.

## Important APIs/Data Structures
- Vector typedefs: `v32i8`, `v16i16`, `v8i32`, `v4i64`.
- Replication macros `V32I8_RVAL`, `V16I16_RVAL`, `V8I32_RVAL`, `V4I64_RVAL`.
- `TEST_FUNC` macro generates wrappers around `__builtin_lasx_xvsll_*`, `__builtin_lasx_xvsrl_*`, and `__builtin_lasx_xvsra_*`.

## Control Flow
There is no runtime logic. Each generated function takes one vector input and returns the result of a builtin invoked with a replicated shift-count vector containing `65` or `-65`. The assembler checks then confirm the backend emitted normalized immediates such as `1`, `7`, `15`, `31`, and `63`.

## Dependencies
- GCC builtin handling for LASX shifts.
- `-mlasx -O2 -save-temps`.
- Assembler scan support in the testsuite.

## Integration Points
- Tests constant folding and legalization between vector operands and immediate-form shift instructions.
- Covers left, logical right, and arithmetic right shifts across all major integer lane widths.

## Risks
- It validates emitted immediates, not lane-by-lane semantic results.
- Because it is assemble-only, operand setup errors that still produce the same mnemonic/immediate pattern may go unnoticed.

## Test/Build Signals
- `dg-do assemble` avoids linking or running.
- The expected assembler contains normalized immediate forms for each width, e.g. `xvslli.b ...,1` and `xvslli.b ...,7`.
