# Research: sources/gcc/gcc/testsuite/gcc.target/sh/sh-relax.c

## Purpose
Check that -mrelax works. DejaGnu runs it as `run { target { { sh-*-* sh?-*-* } && { ! { sh*-*-vxworks* && nonpic } } } }`.

## Important APIs/Data Structures
- Defined functions: `f`, `qwerty`, `main`.
- Important data structures are limited to scalar parameters, locals, and target-visible ABI types in the helper signatures.

## Control Flow
- Control enters through `f`, `qwerty`, `main` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Observable control-flow signals: `if` branches, `switch` dispatch, a `main` harness, `abort`-based checks.

## Dependencies
- Primary DejaGnu action: `run { target { { sh-*-* sh?-*-* } && { ! { sh*-*-vxworks* && nonpic } } } }`.
- Target/build options in this file: `dg-options "-O1 -mrelax"`.

## Integration Points
- The main integration point is the SuperH (SH) backend itself: the source is intentionally small so that instruction selection, prologue generation, calling convention handling, or relaxation behavior is directly visible.
- Runtime-oriented files also integrate with the target ABI and C runtime because success depends on actual execution, preserved values, or hardware state.

## Risks
- Run coverage is semantically stronger, but it is sensitive to target availability, OS support, and hardware feature gating.

## Test/Build Signals
- Directive signals: `dg-do run { target { { sh-*-* sh?-*-* } && { ! { sh*-*-vxworks* && nonpic } } } }`; `dg-options "-O1 -mrelax"`.
- There are no `dg-final` scan directives in this file, so the primary signal is whether compile/link/run succeeds under the requested target settings.
