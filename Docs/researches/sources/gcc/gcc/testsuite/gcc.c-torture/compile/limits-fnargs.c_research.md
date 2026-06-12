# Research: sources/gcc/gcc/testsuite/gcc.c-torture/compile/limits-fnargs.c

## Purpose
This file is an implementation-limits stress testcase for the C front end and lowering pipeline. It primarily exercises macro-expanded implementation limits. The source is intentionally small and self-contained so the testsuite can isolate compiler behavior without runtime harness noise.

## Important APIs/Data Structures
- Functions: `caller`.
- Types/data shapes: no reusable named aggregate dominates the file; most coverage is through scalars, pointers, or anonymous temporaries.
- Macros/constants: `PAR1`, `PAR2`, `PAR3`, `PAR4`, `PAR5`, `PAR6`, `ARG1`, `ARG2`, `ARG3`, `ARG4`.
- External interfaces: `func`.

## Control Flow
Defined entry points are `caller`. Calls, declarations, and expressions are arranged to force parsing, type checking, lowering, and optimization in the compile-only torture harness.

## Dependencies
No project-local headers are required; the testcase mostly relies on built-in language support and any target defaults the harness provides. External declarations such as `func` are compile-time placeholders rather than runtime dependencies in this directory. DejaGnu controls: `dg-timeout-factor 4.0 `; `dg-require-effective-target run_expensive_tests `.

## Integration Points
The file integrates with GCC through the compile-only torture harness, so its first contract is successful parsing, gimplification, optimization, and backend lowering. Target gating ties the testcase to backend capabilities or ABI details that are not globally available.

## Risks
Key risks are minimal reproducer shape can hide intent unless it is read together with the original regression history; compile-only coverage cannot catch runtime semantic drift.

## Test/Build Signals
Build/test signal comes from explicit DejaGnu-driven compile coverage, effective-target gating, scaled resource budget for stress cases.
