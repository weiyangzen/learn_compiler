# Research: sources/gcc/gcc/testsuite/c-c++-common/asm-invalid-operand-1.c

## Purpose
PR middle-end/123709. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. Inline assembly syntax is the main surface being validated.

## Important APIs and Data Structures
- Functions under test: `test1`.
- Most of the semantic load lives in DejaGnu directives attached to specific lines, so source layout and exact declarations matter.

## Control Flow
The file has only lightweight executable structure. Compilation itself is the assertion, so the control-flow shape mainly exists to anchor warnings, errors, or optimizer dumps on stable source lines.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `/* { dg-options "" } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/asm-invalid-operand-1.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `asm volatile("%i\n" /* { dg-error "operand number out of range" } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.
- Inline-assembly tests are sensitive to parser details, optimizer rewrites, and backend feature availability.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `/* { dg-options "" } */`.
- Diagnostic expectations: `asm volatile("%i\n" /* { dg-error "operand number out of range" } */`.
