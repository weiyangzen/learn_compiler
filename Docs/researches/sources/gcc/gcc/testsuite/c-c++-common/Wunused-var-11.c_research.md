# Research: sources/gcc/gcc/testsuite/c-c++-common/Wunused-var-11.c

## Purpose
This file is a warning testcase for unused declarations, parameters, values, typedefs, or locals. It attaches GCC attributes directly to declarations so the diagnostic engine inspects explicit metadata, not inferred behavior alone.

## Important APIs/Data Structures
- Functions defined: `f1(void)`.
- Key calls/builtins: `__attribute__`.

## Control Flow
The executable surface is split across 1 function definition(s): `f1`. Control flow is mostly linear; the testcase relies on declaration shape and single-path execution more than runtime behavior.

## Dependencies
- Includes: none; the file is self-contained or relies on compiler builtins and explicit forward declarations.
- External/compiler dependencies: limited to the DejaGNU testsuite harness and the warning option named in the file directives.

## Integration Points
- This source plugs into the shared `c-c++-common` DejaGNU suite and is compiled to validate front-end diagnostics rather than runtime output.
- Compiler option hooks: `-Wunused`.

## Risks
- The main regression risk is silent broadening or narrowing of the warning heuristic that this minimal testcase isolates.

## Test/Build Signals
- Line count: 12; function definitions: 1; includes: 0.
- `dg-do`: `compile`.
- `dg-options`: `-Wunused`.
- Expected diagnostic directives: none explicit; the testcase is checking successful compilation or the absence of diagnostics via `dg-bogus`/option control.
