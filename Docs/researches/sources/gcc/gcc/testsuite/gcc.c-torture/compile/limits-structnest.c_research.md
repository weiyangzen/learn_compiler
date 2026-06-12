# Research: sources/gcc/gcc/testsuite/gcc.c-torture/compile/limits-structnest.c

## Purpose
This file is an implementation-limits stress testcase for the C front end and lowering pipeline. It primarily exercises aggregate layout and field access, macro-expanded implementation limits. The source is intentionally small and self-contained so the testsuite can isolate compiler behavior without runtime harness noise.

## Important APIs/Data Structures
- Functions: no full function body is defined; the file mainly contributes declarations or top-level initializers.
- Types/data shapes: `s`.
- Macros/constants: `LIM1`, `LIM2`, `LIM3`, `LIM4`, `LIM5`, `LIM6`, `LIM7`, `RBR1`, `RBR2`, `RBR3`.

## Control Flow
The file has no full function body, so control-flow coverage comes from declarations, initializers, or top-level expressions that still need to parse and lower correctly.

## Dependencies
No project-local headers are required; the testcase mostly relies on built-in language support and any target defaults the harness provides. The file inherits the default `gcc.c-torture/compile` behavior with no extra harness directives.

## Integration Points
The file integrates with GCC through the compile-only torture harness, so its first contract is successful parsing, gimplification, optimization, and backend lowering.

## Risks
Key risks are ABI/layout sensitivity in aggregate passing or field access lowering; limited runtime observability because the test only proves compile-time acceptance.

## Test/Build Signals
Build/test signal comes from default compile-only regression coverage in `gcc.c-torture/compile`.
