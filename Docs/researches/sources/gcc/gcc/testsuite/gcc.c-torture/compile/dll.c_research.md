# Research: sources/gcc/gcc/testsuite/gcc.c-torture/compile/dll.c

## Purpose
This file is a standalone gcc.c-torture compile testcase for a narrow parser, optimizer, or backend behavior. It primarily exercises attribute handling and section retention. The source is intentionally small and self-contained so the testsuite can isolate compiler behavior without runtime harness noise.

## Important APIs/Data Structures
- Functions: `func1`, `internal`, `func2`.
- Types/data shapes: no reusable named aggregate dominates the file; most coverage is through scalars, pointers, or anonymous temporaries.
- External interfaces: `int`.

## Control Flow
Defined entry points are `func1`, `internal`, `func2`. The main control-flow shape includes explicit returns. Calls, declarations, and expressions are arranged to force parsing, type checking, lowering, and optimization in the compile-only torture harness.

## Dependencies
No project-local headers are required; the testcase mostly relies on built-in language support and any target defaults the harness provides. External declarations such as `int` are compile-time placeholders rather than runtime dependencies in this directory. DejaGnu controls: `dg-require-dll "" `.

## Integration Points
The file integrates with GCC through the compile-only torture harness, so its first contract is successful parsing, gimplification, optimization, and backend lowering. Attributes connect the C front end to symbol placement, section handling, visibility, or hot/cold partitioning logic.

## Risks
Key risks are target-specific expectations that may not generalize across all backends.

## Test/Build Signals
Build/test signal comes from explicit DejaGnu-driven compile coverage.
