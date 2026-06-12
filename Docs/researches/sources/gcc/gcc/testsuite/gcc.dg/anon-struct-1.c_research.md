# Research: sources/gcc/gcc/testsuite/gcc.dg/anon-struct-1.c

## Purpose
In strict ISO C mode, we don't recognize the anonymous struct/union extension or any Microsoft extensions. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The test is mostly declaration-driven and relies on compile-time constraints rather than a runtime path.

## Important APIs/Data Structures
Type aliases: typedef struct A typedef_A. Named structs/unions/enums referenced: struct A, struct B, struct C, struct D, struct E, struct F, struct G, struct H, ....

## Control Flow
The file has little executable flow and instead relies on declaration layout or static constraints to trigger the intended compiler behavior.

## Dependencies
Dependencies are deliberately sparse so the test isolates one compiler feature with minimal ambient context.

## Integration Points
Expected diagnostics are embedded inline through DejaGnu markers: dg-warning. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Relevant directives/comments: /* { dg-options "-std=iso9899:1990 -pedantic" } */. Signal summary: warnings=5, errors=0, bogus-checks=0, messages=0, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0. Compile-time assertions are also encoded with negative-size arrays or similar constant-expression traps.
