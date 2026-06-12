# Research: sources/gcc/gcc/testsuite/gcc.dg/comp-return-1.c

## Purpose
Regression for composite return-type formation when merging prototype and old-style function declarations that use array typedef return types.

## Important APIs/Data Structures
Defined functions: `g`.

## Control Flow
Old-style and prototype declarations are merged first; then `g` assigns each return value to an incompatible `a10 *`. The file confirms the merged return type remains precise enough for later assignment diagnostics.

## Dependencies
Primary DejaGnu controls: `dg-do compile, dg-error "incompatible" "f1", dg-error "incompatible" "f2", dg-error "incompatible" "f3", dg-error "incompatible" "f4"`.

## Integration Points
Integrates with the C front end's parser, type checker, constant-expression evaluator, and warning/error emission paths. The file's inline `dg-error`, `dg-warning`, or `dg-bogus` directives are the contract with the testsuite harness.

## Risks
Composite type formation across old-style and prototype declarations is niche but dangerous; if GCC merges too loosely, later assignments may miss real incompatibilities.

## Test/Build Signals
Compile-only test.
