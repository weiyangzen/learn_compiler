# Research: sources/gcc/gcc/testsuite/gcc.c-torture/compile/complex-1.c

## Purpose
This file is a standalone gcc.c-torture compile testcase for a narrow parser, optimizer, or backend behavior. It primarily exercises complex-number lowering, floating-point code generation. The source is intentionally small and self-contained so the testsuite can isolate compiler behavior without runtime harness noise.

## Important APIs/Data Structures
- Functions: `f`, `g`.
- Types/data shapes: no reusable named aggregate dominates the file; most coverage is through scalars, pointers, or anonymous temporaries.
- External interfaces: `u`, `v`.

## Control Flow
Defined entry points are `f`, `g`. Calls, declarations, and expressions are arranged to force parsing, type checking, lowering, and optimization in the compile-only torture harness.

## Dependencies
No project-local headers are required; the testcase mostly relies on built-in language support and any target defaults the harness provides. External declarations such as `u`, `v` are compile-time placeholders rather than runtime dependencies in this directory. The file inherits the default `gcc.c-torture/compile` behavior with no extra harness directives.

## Integration Points
The file integrates with GCC through the compile-only torture harness, so its first contract is successful parsing, gimplification, optimization, and backend lowering. Complex values exercise ABI-sensitive lowering for calls, temporaries, and scalar decomposition.

## Risks
Key risks are ABI/layout sensitivity in aggregate passing or field access lowering.

## Test/Build Signals
Build/test signal comes from default compile-only regression coverage in `gcc.c-torture/compile`.
