# Research: sources/gcc/gcc/testsuite/gcc.c-torture/compile/ext.c

## Purpose
This file is a standalone gcc.c-torture compile testcase for a narrow parser, optimizer, or backend behavior. It primarily exercises bit-field layout, aggregate layout and field access. The source is intentionally small and self-contained so the testsuite can isolate compiler behavior without runtime harness noise.

## Important APIs/Data Structures
- Functions: `main`.
- Types/data shapes: `foo`.

## Control Flow
Defined entry points are `main`. The main control-flow shape includes explicit returns. Calls, declarations, and expressions are arranged to force parsing, type checking, lowering, and optimization in the compile-only torture harness.

## Dependencies
No project-local headers are required; the testcase mostly relies on built-in language support and any target defaults the harness provides. DejaGnu controls: `dg-additional-options "-std=gnu89" `.

## Integration Points
The file integrates with GCC through the compile-only torture harness, so its first contract is successful parsing, gimplification, optimization, and backend lowering.

## Risks
Key risks are ABI/layout sensitivity in aggregate passing or field access lowering.

## Test/Build Signals
Build/test signal comes from explicit DejaGnu-driven compile coverage, custom option coverage.
