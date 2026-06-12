# Research: sources/gcc/gcc/config/i386/bmiintrin.h

## Purpose
Defines the BMI1 scalar intrinsics for trailing-zero count, bit-field extract, AND-NOT, and one-bit isolate/mask/reset helpers.

## Important APIs/Data Structures
- `_tzcnt_u16`, `_tzcnt_u32`, `_tzcnt_u64`
- `_andn_u32`, `_andn_u64`
- `__bextr_u32`, `_bextr_u32`, and 64-bit counterparts
- `_blsi_*`, `_blsmsk_*`, `_blsr_*`

## Control Flow
The header enables `bmi` if needed, then exposes a mix of direct builtins and tiny C expressions. Some APIs have double-underscore and single-underscore spellings; the public form often forwards to the internal helper. `_bextr_*` packs start and length into the builtin's control operand.

## Dependencies
Requires `<x86gprintrin.h>` and backend builtins for `tzcnt` and `bextr`. Simpler one-bit helpers rely on pure C expressions.

## Integration Points
This file is the BMI1 companion to `bmi2intrin.h` and feeds scalar bit-manipulation code in user programs. It also mirrors Intel intrinsic naming closely, including alternate helper spellings.

## Risks
Using C expressions for some intrinsics means behavior is semantically correct but not inherently instruction-forcing; codegen quality depends on optimization. The duplicate helper names can also complicate documentation and debugger views.

## Test/Build Signals
Compile tests should cover 16/32/64-bit forms and both helper-name variants. Assembly checks are especially useful for `tzcnt` and `bextr`, while semantic tests can validate the expression-based helpers.
