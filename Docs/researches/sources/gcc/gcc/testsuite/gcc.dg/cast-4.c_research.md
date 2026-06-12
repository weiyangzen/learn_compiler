# Research: sources/gcc/gcc/testsuite/gcc.dg/cast-4.c

## Purpose
Checks that converting a pointer value to a narrower integer still produces the expected size-mismatch warning even when `-pedantic-errors` is enabled.

## Important APIs/Data Structures
Defined functions: `f`. External contracts used by the test: `int i`. `struct s`, `union u`, and scalar globals (`i`, `l`, `c`, `p`) are reused as representative operands for each cast category.

## Control Flow
Almost all work happens inside one function that enumerates cast expressions line by line. GCC walks each expression independently, so the file behaves as a diagnostic checklist rather than a runtime algorithm.

## Dependencies
Primary DejaGnu controls: `dg-do compile, dg-options "-std=gnu99 -pedantic-errors", dg-warning "cast from pointer to integer of different size"`.

## Integration Points
Integrates with the C front end's parser, type checker, constant-expression evaluator, and warning/error emission paths. The file's inline `dg-error`, `dg-warning`, or `dg-bogus` directives are the contract with the testsuite harness.

## Risks
The risk area is diagnostic precision: GCC has to distinguish hard constraints, pedantic-only extensions, qualifier loss, and size-mismatch warnings without collapsing them into generic cast failures.

## Test/Build Signals
Compile-only test. Key options: `dg-options "-std=gnu99 -pedantic-errors"`.
