# Research: sources/gcc/gcc/testsuite/c-c++-common/Wunused-local-typedefs.c

## Purpose
This file is a warning testcase for unused declarations, parameters, values, typedefs, or locals. It attaches GCC attributes directly to declarations so the diagnostic engine inspects explicit metadata, not inferred behavior alone.

## Important APIs/Data Structures
- Functions defined: `test_warn(void)`, `test0(void)`, `test1(void)`, `test2(void)`, `test7(void)`, `test8(void)`.
- Key calls/builtins: `__attribute__`, `func`.
- Important data structures/types: typedefs `foo`.

## Control Flow
The executable surface is split across 6 function definition(s): `test_warn`, `test0`, `test1`, `test2`, `test7`, `test8`. Control flow is mostly linear; the testcase relies on declaration shape and single-path execution more than runtime behavior.

## Dependencies
- Includes: none; the file is self-contained or relies on compiler builtins and explicit forward declarations.
- External/compiler dependencies: limited to the DejaGNU testsuite harness and the warning option named in the file directives.

## Integration Points
- This source plugs into the shared `c-c++-common` DejaGNU suite and is compiled to validate front-end diagnostics rather than runtime output.
- Compiler option hooks: `-Wunused-local-typedefs`.

## Risks
- The test is coupled to exact diagnostic wording; changes near `locally defined but not used` can break the expectation even if the underlying warning remains semantically correct.

## Test/Build Signals
- Line count: 44; function definitions: 6; includes: 0.
- `dg-do`: `compile`.
- `dg-options`: `-Wunused-local-typedefs`.
- Expected diagnostic directives: 1 warnings.
