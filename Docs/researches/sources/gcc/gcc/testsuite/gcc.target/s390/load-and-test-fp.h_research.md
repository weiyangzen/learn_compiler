# Research: sources/gcc/gcc/testsuite/gcc.target/s390/load-and-test-fp.h

## Purpose
This file is a GCC testsuite header fixture named `load-and-test-fp.h` under `sources/gcc/gcc/testsuite/gcc.target/s390`. It exists to be included by sibling tests rather than compiled as a standalone case. Its main purpose is to lock down the helper prototypes shared by the load-and-test floating-point instruction tests. Most of the interesting surface is macro-generated via `test`.

## Important APIs/data structures
File-scope objects or declarations include `gl`. Macro-generated API or testcase scaffolding comes from `test(N, CMP)`, `test(eq, ==)`, `test(ne, !=)`, `test(ge, >=)`, `test(gt, >)`, `test(le, <=)`, `test(lt, <)`. Supporting local macros include `test`.

## Control flow
The header contributes shared declarations, macros, or helper bodies; including translation units provide the surrounding harness and observable checks. Macro expansion through `test` creates repeated test instances without duplicating handwritten control flow. Raw source flow markers include 2 `if` condition(s), 1 `return` site(s).

## Dependencies
The file has no standalone test action of its own; build mode and target gating are inherited from the translation units that include it.

## Integration points
The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, assembler text, tree dumps, and runtime results become the pass/fail interface. Because the file is a header fixture, its integration surface is indirect: changing it alters multiple includers at once.

## Risks
Because this file is shared rather than standalone, a small edit can fan out into many sibling tests and create nonlocal breakage.

## Test/build signals
The file relies on the default testsuite build path with no additional signal beyond successful processing.
