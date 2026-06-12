# Research: sources/gcc/gcc/testsuite/gcc.c-torture/compile/packed-aligned-1.c

## Purpose
This file is a standalone gcc.c-torture compile testcase for a narrow parser, optimizer, or backend behavior. It primarily exercises aggregate layout and field access, floating-point code generation, vectorized or packed storage rules. The source is intentionally small and self-contained so the testsuite can isolate compiler behavior without runtime harness noise.

## Important APIs/Data Structures
- Functions: `g`.
- Types/data shapes: `c`.

## Control Flow
Defined entry points are `g`. Calls, declarations, and expressions are arranged to force parsing, type checking, lowering, and optimization in the compile-only torture harness.

## Dependencies
No project-local headers are required; the testcase mostly relies on built-in language support and any target defaults the harness provides. The file inherits the default `gcc.c-torture/compile` behavior with no extra harness directives.

## Integration Points
The file integrates with GCC through the compile-only torture harness, so its first contract is successful parsing, gimplification, optimization, and backend lowering.

## Risks
Key risks are ABI/layout sensitivity in aggregate passing or field access lowering.

## Test/Build Signals
Build/test signal comes from default compile-only regression coverage in `gcc.c-torture/compile`.
