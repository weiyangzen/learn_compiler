# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/globalreg-1.c

## Purpose
This is a massively distilled test case based upon mm/memory.c:unmap_vmas() in the Linux kernel when compiled on sparc64 for SMP which uses a global register as the base of the per-cpu variable area. Because of a bug in global register handling in the dataflow code, the loop-invariant pass would move 'expression(regval)' outside of the loop. DejaGnu runs it as `run`.

## Important APIs/Data Structures
- Defined functions: `expression`, `func`, `__attribute__`, `main`.
- Important data structures are limited to scalar parameters, locals, and target-visible ABI types in the helper signatures.
- Attributes/signatures that matter for lowering: `noinline`.

## Control Flow
- Control enters through `expression`, `func`, `__attribute__`, `main` and proceeds through small helpers that isolate one addressing mode, builtin, ABI edge case, or optimizer pattern at a time.
- Observable control-flow signals: `for` loops, `if` branches, inline assembly, a `main` harness, `abort`-based checks.

## Dependencies
- Primary DejaGnu action: `run`.
- Target/build options in this file: `dg-options "-std=gnu99 -Os"`.

## Integration Points
- The main integration point is the SPARC backend itself: the source is intentionally small so that instruction selection, prologue generation, calling convention handling, or relaxation behavior is directly visible.
- Runtime-oriented files also integrate with the target ABI and C runtime because success depends on actual execution, preserved values, or hardware state.

## Risks
- Run coverage is semantically stronger, but it is sensitive to target availability, OS support, and hardware feature gating.

## Test/Build Signals
- Directive signals: `dg-do run`; `dg-options "-std=gnu99 -Os"`.
- There are no `dg-final` scan directives in this file, so the primary signal is whether compile/link/run succeeds under the requested target settings.
