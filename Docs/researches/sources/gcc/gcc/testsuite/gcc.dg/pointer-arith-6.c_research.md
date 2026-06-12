# Research: sources/gcc/gcc/testsuite/gcc.dg/pointer-arith-6.c

## Purpose
- This file exercises diagnostics for arithmetic on non-standard pointer categories, especially `void *` and function pointers. Its purpose is to lock down GCC's warning and error behavior for the specific operator forms present in the body.

## Important APIs/Data Structures
- The key API surface is the C pointer arithmetic operator set: `+`, `-`, compound assignment, subscripting, and pointer difference.
- Global `void *` and function-pointer variables are used as minimal operands so diagnostics are attributable to type rules rather than surrounding logic.

## Control Flow
- The central function evaluates a flat list of arithmetic and subscripting expressions on global operands, making each operator form independently visible to the front end.
- Because the expressions are side-effect-free or minimal, the test's observable behavior is solely the emitted warnings and errors during compilation.

## Dependencies
- The file is mostly self-contained and relies on GCC builtins, standard syntax, or forward declarations rather than large local includes.

## Integration Points
- The main integration point is GCC front-end semantic analysis: the test feeds a source pattern to the parser/type checker and expects the listed diagnostics.

## Risks
- These tests encode GNU C pointer-extension policy. Changes in default dialect handling or diagnostic severity can create churn even when the underlying operations still parse.

## Test/Build Signals
- Compilation mode is declared inline via `/* { dg-do compile } */`.
- Driver options are part of the test contract via `/* { dg-options "-Wpointer-arith" } */`.
- An inline diagnostic expectation appears in `sizeof (v); /* { dg-warning "invalid application of 'sizeof' to a void type" } */`.
- An inline diagnostic expectation appears in `sizeof (void); /* { dg-warning "invalid application of 'sizeof' to a void type" } */`.
- An inline diagnostic expectation appears in `sizeof (f); /* { dg-warning "invalid application of 'sizeof' to a function type" } */`.
- An inline diagnostic expectation appears in `sizeof (void (void)); /* { dg-warning "invalid application of 'sizeof' to a function type" } */`.
