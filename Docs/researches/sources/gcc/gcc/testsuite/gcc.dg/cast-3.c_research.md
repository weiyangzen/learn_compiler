# Research: sources/gcc/gcc/testsuite/gcc.dg/cast-3.c

## Purpose
Stress-tests invalid and questionable casts under GNU99 plus `-pedantic-errors`, covering array/function casts, scalar-to-aggregate conversions, union casts, pointer-width mismatches, and scalar-context misuse.

## Important APIs/Data Structures
Defined functions: `f`. Declared data types: `s, u`. `struct s`, `union u`, and scalar globals (`i`, `l`, `c`, `p`) are reused as representative operands for each cast category.

## Control Flow
Almost all work happens inside one function that enumerates cast expressions line by line. GCC walks each expression independently, so the file behaves as a diagnostic checklist rather than a runtime algorithm.

## Dependencies
Primary DejaGnu controls: `dg-do compile, dg-options "-std=gnu99 -pedantic-errors", dg-error "cast specifies array type", dg-error "cast specifies function type", dg-error "ISO C forbids casting nonscalar to the same type", dg-error "conversion to non-scalar type requested", dg-error "ISO C forbids casts to union type", dg-error "cast to union type from type not present in union"`.

## Integration Points
Integrates with the C front end's parser, type checker, constant-expression evaluator, and warning/error emission paths. The file's inline `dg-error`, `dg-warning`, or `dg-bogus` directives are the contract with the testsuite harness.

## Risks
The risk area is diagnostic precision: GCC has to distinguish hard constraints, pedantic-only extensions, qualifier loss, and size-mismatch warnings without collapsing them into generic cast failures.

## Test/Build Signals
Compile-only test. Key options: `dg-options "-std=gnu99 -pedantic-errors"`.
