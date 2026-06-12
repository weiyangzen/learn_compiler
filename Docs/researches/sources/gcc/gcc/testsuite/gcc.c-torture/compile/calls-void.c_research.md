# Research: sources/gcc/gcc/testsuite/gcc.c-torture/compile/calls-void.c

## Purpose
This file is a standalone gcc.c-torture compile testcase for a narrow parser, optimizer, or backend behavior. It primarily exercises expression lowering and optimizer stability. The source is intentionally small and self-contained so the testsuite can isolate compiler behavior without runtime harness noise.

## Important APIs/Data Structures
- Functions: `f1`, `f2`, `f3`, `f4`, `f5`.
- Types/data shapes: no reusable named aggregate dominates the file; most coverage is through scalars, pointers, or anonymous temporaries.

## Control Flow
Defined entry points are `f1`, `f2`, `f3`, `f4`, `f5`. Calls, declarations, and expressions are arranged to force parsing, type checking, lowering, and optimization in the compile-only torture harness.

## Dependencies
No project-local headers are required; the testcase mostly relies on built-in language support and any target defaults the harness provides. DejaGnu controls: `dg-require-effective-target ptr32plus `; `dg-require-effective-target untyped_assembly `; `dg-require-effective-target indirect_calls `; `dg-additional-options "-std=gnu89" `.

## Integration Points
The file integrates with GCC through the compile-only torture harness, so its first contract is successful parsing, gimplification, optimization, and backend lowering. Target gating ties the testcase to backend capabilities or ABI details that are not globally available.

## Risks
Key risks are minimal reproducer shape can hide intent unless it is read together with the original regression history; compile-only coverage cannot catch runtime semantic drift.

## Test/Build Signals
Build/test signal comes from explicit DejaGnu-driven compile coverage, custom option coverage, effective-target gating.
