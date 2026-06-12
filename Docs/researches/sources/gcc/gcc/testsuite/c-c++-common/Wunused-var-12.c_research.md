# Research: sources/gcc/gcc/testsuite/c-c++-common/Wunused-var-12.c

## Purpose
This file is a warning testcase for unused declarations, parameters, values, typedefs, or locals. It attaches GCC attributes directly to declarations so the diagnostic engine inspects explicit metadata, not inferred behavior alone.

## Important APIs/Data Structures
- Functions defined: `foo(void)`, `bar(void)`.
- Key calls/builtins: `__attribute__`, `__vector_size__`.

## Control Flow
The executable surface is split across 2 function definition(s): `foo`, `bar`. Control flow is mostly linear; the testcase relies on declaration shape and single-path execution more than runtime behavior.

## Dependencies
- Includes: none; the file is self-contained or relies on compiler builtins and explicit forward declarations.
- External/compiler dependencies: limited to the DejaGNU testsuite harness and the warning option named in the file directives.

## Integration Points
- This source plugs into the shared `c-c++-common` DejaGNU suite and is compiled to validate front-end diagnostics rather than runtime output.
- Compiler option hooks: `-Wunused`, `-fno-common`.
- Some directives are target-gated, so the file also serves as a portability check for architecture-, ABI-, or language-version-specific behavior.

## Risks
- The test is coupled to exact diagnostic wording; changes near `set but not used` can break the expectation even if the underlying warning remains semantically correct.
- Language mode, target gating, or hosted-library availability can hide failures on one configuration while exposing them on another.

## Test/Build Signals
- Line count: 26; function definitions: 2; includes: 0.
- `dg-do`: `compile`.
- `dg-options`: `-Wunused`.
- `dg-additional-options`: `-fno-common`.
- Expected diagnostic directives: 1 warnings.
