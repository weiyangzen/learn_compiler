# Research: sources/gcc/gcc/testsuite/gcc.dg/c99-vla-1.c

## Purpose
This regression test covers PR 3467 by verifying that a typedef to a variable length array is accepted in C99. The `dg-bogus` annotation specifically protects against an incorrect diagnostic claiming that C99 forbids variable length arrays in typedefs.

## Important APIs/data structures
- DejaGnu directives:
  - `dg-do compile`
  - `dg-options "-std=iso9899:1999 -pedantic-errors"`
  - `dg-bogus "forbids variable length array"` on the typedef line.
- Function under test:
  - `void tdef (int n)`
- VLA typedef and uses:
  - `typedef int A[n];`
  - `A a;`
  - `A *p;`
  - `p = &a;`

## Control flow
Runtime behavior is irrelevant; semantic acceptance is the target:
1. `tdef` takes runtime-dependent bound `n`.
2. Inside block scope, `typedef int A[n];` defines `A` as a VLA type.
3. The test instantiates an object `a` of type `A` and a pointer `p` to that VLA type.
4. `p = &a;` checks that the typedef propagates consistently into later declarations and addressability.
5. The harness ensures no bogus diagnostic about forbidden VLAs appears.

## Dependencies
- GCC support for C99 variable length arrays and variably modified typedefs.
- DejaGnu diagnostic filtering, specifically `dg-bogus`.
- Pedantic C99 mode, which makes the regression meaningful because acceptance must still hold under strict conformance.

## Integration points
- Exercises the boundary between type declaration semantics and block-scoped VLA evaluation.
- Confirms typedef handling stays consistent with ordinary VLA object declarations.
- Protects a bug-fix area where parser or semantic code may special-case typedefs incorrectly.

## Risks
- The test is narrowly scoped to acceptance of one form; it does not validate code generation, lifetime rules, or interactions with nested scopes.
- The diagnostic string match is tied to one historical bad message, so a differently worded but semantically wrong warning could escape unless it still fails compilation.
- Because the file has no runtime execution, stack-allocation behavior for the VLA is not exercised beyond type formation.

## Test/build signals
- Pass signal: compile succeeds and does not emit the bogus VLA-forbidden diagnostic.
- Failure signal: any rejection of `typedef int A[n];` or inconsistent typing of `a`, `p`, and `&a`.
- The presence of both object and pointer uses makes the test stronger than a typedef-only declaration check.
