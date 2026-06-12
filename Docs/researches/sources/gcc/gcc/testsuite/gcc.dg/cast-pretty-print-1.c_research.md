# Research: sources/gcc/gcc/testsuite/gcc.dg/cast-pretty-print-1.c

## Purpose
Verifies diagnostics pretty-print cast expressions consistently when a casted integer is called as if it were a function.

## Important APIs/Data Structures
Defined functions: `f`. `struct s`, `union u`, and scalar globals (`i`, `l`, `c`, `p`) are reused as representative operands for each cast category.

## Control Flow
Almost all work happens inside one function that enumerates cast expressions line by line. GCC walks each expression independently, so the file behaves as a diagnostic checklist rather than a runtime algorithm.

## Dependencies
Primary DejaGnu controls: `dg-do compile, dg-options "", dg-error "called object '\\(unsigned int\\)i' is not a function", dg-error "called object '\\(char\\)i' is not a function"`.

## Integration Points
Integrates with the C front end's parser, type checker, constant-expression evaluator, and warning/error emission paths. The file's inline `dg-error`, `dg-warning`, or `dg-bogus` directives are the contract with the testsuite harness.

## Risks
The risk area is diagnostic precision: GCC has to distinguish hard constraints, pedantic-only extensions, qualifier loss, and size-mismatch warnings without collapsing them into generic cast failures.

## Test/Build Signals
Compile-only test. Key options: `dg-options ""`.
