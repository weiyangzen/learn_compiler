# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-alloc_size-12.c

## Purpose
This compile-only regression test validates the semantic rules of `alloc_size`. It checks that GCC warns about invalid return types, invalid parameter references, and nonsensical operand types instead of silently accepting them.

## Important APIs/Data Structures
- `Macro `ASIZE(...)` wrapping `alloc_size`.`
- `Declarations that misuse the attribute on non-pointer returns, invalid parameter positions, wrong operand types, and non-integer parameter types.`
- `Examples include strings, pointers, structs, and a function-pointer return type.`

## Control Flow
The file builds a progression of declarations that each break one rule of the attribute contract. The attached warnings describe whether the return type is incompatible, the referenced parameter does not exist, or the operand's type cannot designate a size parameter.

## Dependencies
Important harness options: `dg-options "-Wall" `.

## Integration Points
It exercises the front-end validation layer for `alloc_size` metadata. The opening source comment frames the testcase as: PR middle-end/81871 - bogus attribute alloc_align accepted Test exercising the problem with attribute alloc_size. { dg-do compile } { dg-options "-Wall" }.

## Risks
Like the `alloc_align` validator tests, this file is sensitive to type-printing and constant-folding behavior in diagnostics.

## Test/Build Signals
The primary harness mode is `dg-do compile `. Diagnostic matching is part of the pass condition via 18 expected warning annotation(s).
