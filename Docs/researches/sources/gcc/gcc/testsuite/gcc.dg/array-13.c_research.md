# Research: sources/gcc/gcc/testsuite/gcc.dg/array-13.c

## Purpose
Verify that GCC's initialized flexible array member extension works properly. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is driven mainly through `main`.

## Important APIs/Data Structures
Functions under test: int main(). Type aliases: typedef int T[]; typedef int T0[0]. Named structs/unions/enums referenced: struct f, struct g. File-scope objects or static assertions: static struct f f = { 4, { 0, 1, 2, 3 } }; static int junk1[] = { -1, -1, -1, -1 }; static struct g g = { 4, { 0, 1, 2, 3 } }; static int junk2[] = { -1, -1, -1, -1 }. External interfaces referenced: extern void abort(void); extern void exit(int).

## Control Flow
Defines 1 function(s): main. Observable branching/iteration constructs: if x1, for x1. Notable operations in the exercised path: abort.

## Dependencies
Some behavior is delegated to external declarations supplied by libc, auxiliary test objects, or target runtime hooks.

## Integration Points
Harness mode: run. Expected diagnostics are embedded inline through DejaGnu markers: dg-warning. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Relevant directives/comments: /* { dg-do run } */ | /* { dg-options "" } */. Signal summary: warnings=1, errors=0, bogus-checks=0, messages=0, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0. Runtime mismatches are converted into hard failures via `abort()`.
