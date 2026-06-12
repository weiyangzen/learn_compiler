# Research: sources/gcc/gcc/testsuite/gcc.target/sh/sh4a-fprun.c

## Purpose
Verify that fsca and fssra yield reasonable results. This test calls the sinf and cosf library functions for targets other than sh4a, but the VxWorks kernel doesn't have those functions. DejaGnu runs it as `run { target { "sh*-*-*" && { ! vxworks_kernel } } }`.

## Important APIs/Data Structures
- Defined functions: `__attribute__`, `__attribute`, `check_f`, `check_d`, `main`.
- Important data structures are limited to scalar parameters, locals, and target-visible ABI types in the helper signatures.
- External includes referenced here: `math.h`, `stdlib.h`.
- Attributes/signatures that matter for lowering: `noinline`.

## Control Flow
- Control enters through `__attribute__`, `__attribute`, `check_f`, `check_d` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Observable control-flow signals: `if` branches, a `main` harness, `abort`-based checks.

## Dependencies
- Primary DejaGnu action: `run { target { "sh*-*-*" && { ! vxworks_kernel } } }`.
- Target/build options in this file: `dg-options "-O -ffast-math"`.
- Source-level dependencies: `math.h`, `stdlib.h`.

## Integration Points
- The main integration point is the SuperH (SH) backend itself: the source is intentionally small so that instruction selection, prologue generation, calling convention handling, or relaxation behavior is directly visible.
- Runtime-oriented files also integrate with the target ABI and C runtime because success depends on actual execution, preserved values, or hardware state.

## Risks
- Run coverage is semantically stronger, but it is sensitive to target availability, OS support, and hardware feature gating.

## Test/Build Signals
- Directive signals: `dg-do run { target { "sh*-*-*" && { ! vxworks_kernel } } }`; `dg-options "-O -ffast-math"`.
- There are no `dg-final` scan directives in this file, so the primary signal is whether compile/link/run succeeds under the requested target settings.
