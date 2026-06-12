# Research: sources/gcc/gcc/testsuite/gcc.c-torture/compile/labels-2.c

## Purpose
This file is a standalone gcc.c-torture compile testcase for a narrow parser, optimizer, or backend behavior. It primarily exercises computed goto or label addresses, builtin folding or expansion, aggregate layout and field access. The source is intentionally small and self-contained so the testsuite can isolate compiler behavior without runtime harness noise.

## Important APIs/Data Structures
- Functions: `f`.
- Types/data shapes: `bp`.

## Control Flow
Defined entry points are `f`. The main control-flow shape includes conditional branches, label-driven jumps, explicit returns. Calls, declarations, and expressions are arranged to force parsing, type checking, lowering, and optimization in the compile-only torture harness.

## Dependencies
No project-local headers are required; the testcase mostly relies on built-in language support and any target defaults the harness provides. DejaGnu controls: `dg-require-effective-target label_values `. GCC-specific builtins make the file depend on front-end recognition plus fold/expand support.

## Integration Points
The file integrates with GCC through the compile-only torture harness, so its first contract is successful parsing, gimplification, optimization, and backend lowering. Target gating ties the testcase to backend capabilities or ABI details that are not globally available.

## Risks
Key risks are ABI/layout sensitivity in aggregate passing or field access lowering.

## Test/Build Signals
Build/test signal comes from explicit DejaGnu-driven compile coverage, effective-target gating.
