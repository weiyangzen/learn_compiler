# Research: sources/gcc/gcc/testsuite/gcc.target/sh/sh-relax-vxworks.c

## Purpose
Check that -mrelax produces the correct error message. DejaGnu runs it as `compile { target { sh-*-vxworks* && nonpic } }`.

## Important APIs/Data Structures
- This translation unit adds no standalone helper functions; its behavior comes from directives and included code.
- Important data structures are limited to scalar parameters, locals, and target-visible ABI types in the helper signatures.

## Control Flow
- The translation unit is organized as a minimal test harness rather than a reusable library component.
- Most helpers are straight-line expressions or memory operations, so the interesting behavior is in instruction selection rather than high-level branching.

## Dependencies
- Primary DejaGnu action: `compile { target { sh-*-vxworks* && nonpic } }`.
- Target/build options in this file: `dg-options "-O1 -mrelax"`.

## Integration Points
- The main integration point is the SuperH (SH) backend itself: the source is intentionally small so that instruction selection, prologue generation, calling convention handling, or relaxation behavior is directly visible.

## Risks
- Compile-only coverage cannot catch semantic regressions that still emit the expected instruction text.

## Test/Build Signals
- Directive signals: `dg-do compile { target { sh-*-vxworks* && nonpic } }`; `dg-options "-O1 -mrelax"`.
- There are no `dg-final` scan directives in this file, so the primary signal is whether compile/link/run succeeds under the requested target settings.
