# Research: sources/gcc/gcc/testsuite/c-c++-common/Wunused-var-15.c

## Purpose
This file is a warning testcase for unused declarations, parameters, values, typedefs, or locals. It attaches GCC attributes directly to declarations so the diagnostic engine inspects explicit metadata, not inferred behavior alone.

## Important APIs/Data Structures
- Functions defined: `foo(V v)`.
- Key calls/builtins: `bar`, `__attribute__`, `vector_size`.

## Control Flow
The executable surface is split across 1 function definition(s): `foo`. Control flow is mostly linear; the testcase relies on declaration shape and single-path execution more than runtime behavior.

## Dependencies
- Includes: none; the file is self-contained or relies on compiler builtins and explicit forward declarations.
- External/compiler dependencies: limited to the DejaGNU testsuite harness and the warning option named in the file directives.

## Integration Points
- This source plugs into the shared `c-c++-common` DejaGNU suite and is compiled to validate front-end diagnostics rather than runtime output.
- Compiler option hooks: `-Wunused -W -Wno-psabi`, `-fno-common`.
- Some directives are target-gated, so the file also serves as a portability check for architecture-, ABI-, or language-version-specific behavior.

## Risks
- Language mode, target gating, or hosted-library availability can hide failures on one configuration while exposing them on another.

## Test/Build Signals
- Line count: 21; function definitions: 1; includes: 0.
- `dg-do`: `compile`.
- `dg-options`: `-Wunused -W -Wno-psabi`.
- `dg-additional-options`: `-fno-common`.
- Expected diagnostic directives: 2 bogus.
- Negative expectations: 2 `dg-bogus` guard(s), including `set but not used`, `set but not used`.
