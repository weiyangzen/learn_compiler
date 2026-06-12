# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/popcnt.c

## Purpose
This file checks that scalar popcount builtins compile to LSX popcount vector instructions rather than generic library-style expansion. It covers several scalar entry points and return types.

## Important APIs/Data Structures
The functions use `__builtin_popcount`, `__builtin_popcountl`, and `__builtin_popcountll`. The relevant test signals are `scan-assembler-not {popcount}` plus target-conditional scans for `vpcnt.d` and `vpcnt.w`.

## Control Flow
Each function is a one-expression wrapper around a popcount builtin, with one variant loading from memory first. There is no runtime harness; the interest is entirely in instruction selection.

## Dependencies
The file depends only on compiler builtins and the testsuite harness. It is compiled with `-O2 -mlsx`, and some expectations are conditioned on `loongarch64*-*-*`.

## Integration Points
This test probes the interface between GCC scalar builtin folding and the LoongArch backend's ability to use LSX vector popcount instructions for scalar results. It therefore touches both builtin expansion and target-specific combine logic.

## Risks
Instruction-count assertions are sensitive to backend refactoring or alternative but still valid lowering strategies. The file also does not verify runtime results directly; it assumes the builtin semantics are already known and focuses on code generation quality.

## Test/Build Signals
The compile-only pass criteria are: no textual `popcount` fallback in assembly, two `vpcnt.d` occurrences on LoongArch64 targets, and four `vpcnt.w` occurrences on the same target class.
