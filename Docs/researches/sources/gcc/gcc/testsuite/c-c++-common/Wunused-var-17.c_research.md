# Research: sources/gcc/gcc/testsuite/c-c++-common/Wunused-var-17.c

## Purpose
This file is a warning testcase for unused declarations, parameters, values, typedefs, or locals. It attaches GCC attributes directly to declarations so the diagnostic engine inspects explicit metadata, not inferred behavior alone.

## Important APIs/Data Structures
- Functions defined: `foo(VI *p, VF *q)`.
- Key calls/builtins: `__builtin_convertvector`, `__attribute__`, `vector_size`.

## Control Flow
The executable surface is split across 1 function definition(s): `foo`. Control flow is mostly linear; the testcase relies on declaration shape and single-path execution more than runtime behavior.

## Dependencies
- Includes: none; the file is self-contained or relies on compiler builtins and explicit forward declarations.
- External/compiler dependencies: compiler builtins such as `__builtin_*` intrinsics.

## Integration Points
- This source plugs into the shared `c-c++-common` DejaGNU suite and is compiled to validate front-end diagnostics rather than runtime output.
- Compiler option hooks: `-O2 -Wunused-but-set-variable`.

## Risks
- The main regression risk is silent broadening or narrowing of the warning heuristic that this minimal testcase isolates.

## Test/Build Signals
- Line count: 19; function definitions: 1; includes: 0.
- `dg-do`: `compile`.
- `dg-options`: `-O2 -Wunused-but-set-variable`.
- Expected diagnostic directives: 4 bogus.
- Negative expectations: 4 `dg-bogus` guard(s), including `set but not used`, `set but not used`, `set but not used`.
