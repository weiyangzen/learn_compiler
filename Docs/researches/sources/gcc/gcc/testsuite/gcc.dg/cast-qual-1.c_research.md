# Research: sources/gcc/gcc/testsuite/gcc.dg/cast-qual-1.c

## Purpose
Tests `-Wcast-qual` behavior for qualifier-preserving and qualifier-dropping conversions, including function qualifiers and volatile data.

## Important APIs/Data Structures
Defined functions: `good_cast`. Qualifier-bearing pointer and function typedefs are the key data model; the source intentionally distinguishes qualifier addition from qualifier loss.

## Control Flow
Almost all work happens inside one function that enumerates cast expressions line by line. GCC walks each expression independently, so the file behaves as a diagnostic checklist rather than a runtime algorithm.

## Dependencies
Primary DejaGnu controls: `dg-do compile, dg-options "-Wcast-qual", dg-bogus "cast discards" "discarding `const' warning", dg-warning "cast discards" "discarding `const' warning", dg-bogus "initialization discards" "discarding `const' warning", dg-warning "initialization discards" "discarding `const' warning"`.

## Integration Points
Integrates with the C front end's parser, type checker, constant-expression evaluator, and warning/error emission paths. The file's inline `dg-error`, `dg-warning`, or `dg-bogus` directives are the contract with the testsuite harness.

## Risks
The risk area is diagnostic precision: GCC has to distinguish hard constraints, pedantic-only extensions, qualifier loss, and size-mismatch warnings without collapsing them into generic cast failures.

## Test/Build Signals
Compile-only test. Key options: `dg-options "-Wcast-qual"`.
