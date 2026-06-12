# Research: sources/gcc/gcc/testsuite/gcc.c-torture/compile/limits-fndefn.c

## Purpose
This file is an implementation-limits stress testcase for the C front end and lowering pipeline. It primarily exercises computed goto or label addresses, macro-expanded implementation limits. The source is intentionally small and self-contained so the testsuite can isolate compiler behavior without runtime harness noise.

## Important APIs/Data Structures
- Functions: `func1`.
- Types/data shapes: no reusable named aggregate dominates the file; most coverage is through scalars, pointers, or anonymous temporaries.
- Macros/constants: `LIM1`, `LIM2`, `LIM3`, `LIM4`, `LIM5`, `LIM6`, `LIM7`.

## Control Flow
Defined entry points are `func1`. The main control-flow shape includes label-driven jumps. Calls, declarations, and expressions are arranged to force parsing, type checking, lowering, and optimization in the compile-only torture harness.

## Dependencies
No project-local headers are required; the testcase mostly relies on built-in language support and any target defaults the harness provides. DejaGnu controls: `dg-skip-if "too complex for avr" { avr-*-* `; `dg-skip-if "no chance for bpf" { bpf-*-* `; `dg-additional-options -Wa,--no-verify { target { nvptx-*-* && { ! __OPTIMIZE__ `; `dg-timeout-factor 4.0 `.

## Integration Points
The file integrates with GCC through the compile-only torture harness, so its first contract is successful parsing, gimplification, optimization, and backend lowering. Target gating ties the testcase to backend capabilities or ABI details that are not globally available.

## Risks
Key risks are minimal reproducer shape can hide intent unless it is read together with the original regression history; compile-only coverage cannot catch runtime semantic drift.

## Test/Build Signals
Build/test signal comes from explicit DejaGnu-driven compile coverage, custom option coverage, scaled resource budget for stress cases.
