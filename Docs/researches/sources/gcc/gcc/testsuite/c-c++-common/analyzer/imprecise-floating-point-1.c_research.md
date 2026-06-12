# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/imprecise-floating-point-1.c

## Purpose
This file is a focused analyzer diagnostic regression that locks in the warning behavior for a very small source pattern.

## Important APIs/data structures
- Defined functions: `test_1`, `test_2`, `alloc_me`, `test_3`, `test_4`, `test_5`, `test_6`
- Externally modeled APIs/calls: `malloc`, `free`, `calloc`, `__builtin_alloca`

## Control flow
- `test_1` (lines 11-19): acquires resources via `malloc`; releases resources via `free`; expects diagnostics including `use of floating-point arithmetic here might yield unexpected results`.
- `test_2` (lines 21-29): acquires resources via `malloc`; releases resources via `free`; expects diagnostics including `use of floating-point arithmetic here might yield unexpected results`.
- `alloc_me` (lines 31-38): acquires resources via `malloc`; expects diagnostics including `use of floating-point arithmetic here might yield unexpected results`.
- `test_3` (lines 40-44): releases resources via `free`; calls local helpers `alloc_me`.
- `test_4` (lines 46-54): acquires resources via `calloc`; releases resources via `free`; expects diagnostics including `use of floating-point arithmetic here might yield unexpected results`.
- `test_5` (lines 56-65): expects diagnostics including `use of floating-point arithmetic here might yield unexpected results`.
- `test_6` (lines 67-76): expects diagnostics including `use of floating-point arithmetic here might yield unexpected results`.

## Dependencies
- Headers: `<stdlib.h>`
- Requires a hosted libc/libstdc++ environment for the modeled runtime calls

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.
- target and runtime availability gates matter here, so portability issues can hide or expose failures depending on the host configuration.

## Test/build signals
- Harness directives: `{ dg-skip-if "requires hosted libstdc++ for stdlib malloc" { ! hostedlib } }`
- Expected warnings: `use of floating-point arithmetic here might yield unexpected results`
- Path/event notes: `operand 'f' is of type 'float'`, `only use operands of an integer type inside the size argument`, `operand '\(\\d|e|f|l|\\.|\\+|\)+' is of type '\(long \)?double'`, `calling 'alloc_me' from 'test_3'`
