# Research: sources/gcc/gcc/testsuite/c-c++-common/initpri2.c

## Purpose
This initialization-priority regression file contributes to the `init_priority` test cluster for `initpri2.c`, either by aggregating helper translation units or by defining one constructor/destructor participant whose ordering is validated at runtime.

## Important APIs/Data Structures
- User-defined types and data shapes: `enum E`.
- Global state/declarations that carry the test condition: `int i`.

## Control Flow
The file relies mainly on top-level declarations and preprocessor checks rather than a multi-function program structure.

## Dependencies
- Initialization-priority tests also depend on constructor/destructor ordering support and, in split variants, on companion translation units included or linked as part of the scenario.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Success is tied to specific diagnostics, including patterns such as `priorities`, `reserved`.

## Risks
- The test is brittle against wording changes: any compiler diagnostic or sanitizer report format drift can fail the test even if the underlying behavior remains correct.

## Test/Build Signals
- Primary harness action: `compile { target init_priority`.
- Compile-time success criteria include matching error/warning regexes embedded next to the triggering source lines.
