# Research: sources/gcc/gcc/testsuite/c-c++-common/asmgoto-2.c

## Purpose
Exercises GCC front-end and optimizer handling for `asm goto` in `asmgoto-2.c`. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. Inline assembly syntax is the main surface being validated.

## Important APIs and Data Structures
- Functions under test: `foo`.
- Most of the semantic load lives in DejaGnu directives attached to specific lines, so source layout and exact declarations matter.

## Control Flow
Control flow is centered on `asm goto` labels and the optimizer's understanding of them. Any apparent branches exist to keep labels, fallthrough edges, or unreachable paths visible to the compiler.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `/* { dg-options "" } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/asmgoto-2.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `asm goto ("" : : : : );	/* { dg-error "expected" } */`; `asm goto ("" : : : "memory");	/* { dg-error "expected" } */`; `asm goto ("" : : : );		/* { dg-error "expected" } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.
- Inline-assembly tests are sensitive to parser details, optimizer rewrites, and backend feature availability.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `/* { dg-options "" } */`.
- Diagnostic expectations: `asm goto ("" : : : : );	/* { dg-error "expected" } */`; `asm goto ("" : : : "memory");	/* { dg-error "expected" } */`; `asm goto ("" : : : );		/* { dg-error "expected" } */`; `asm goto ("" : : "r" (i));	/* { dg-error "expected" } */`.
