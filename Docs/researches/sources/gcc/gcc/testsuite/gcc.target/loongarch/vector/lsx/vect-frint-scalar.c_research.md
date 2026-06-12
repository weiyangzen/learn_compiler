# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/vect-frint-scalar.c

## Purpose
This file tests scalar floating rounding builtins under `-ffp-int-builtin-inexact`, where GCC is allowed to use LSX rounding instructions for several operations. It checks how builtin functions like `ceil`, `floor`, `trunc`, and `roundeven` are lowered on an LSX target.

## Important APIs/Data Structures
The macro `test(func, suffix)` generates wrappers for `__builtin_ceil`, `__builtin_floor`, `__builtin_trunc`, `__builtin_roundeven`, `__builtin_nearbyint`, and `__builtin_rint` in float and double forms. The harness scans for `vfrintrp.*`, `vfrintrm.*`, `vfrintrz.*`, `vfrintrne.*`, replication instructions `vreplvei.w`/`vreplvei.d`, PLT calls for `nearbyint`, and scalar `frint.s`/`frint.d` for `rint`.

## Control Flow
Each generated function simply returns the result of one builtin on its argument. The interesting behavior is entirely in code generation rather than runtime logic.

## Dependencies
The file is self-contained and relies on builtins plus DejaGNU assembly scanning. It is compiled with `-O2 -mlsx -ffp-int-builtin-inexact -mcmodel=normal`.

## Integration Points
This test sits at the interface of builtin semantics, floating-point exception policy, and LSX lowering. It also checks that GCC first replicates scalar values into vector form before using LSX vector rounding instructions.

## Risks
The test assumes specific implementation choices, such as `vreplvei` counts and exact instruction families, so backend refactors may require test updates even if behavior stays valid. It also intentionally exempts `nearbyint` and `rint`, which use different semantic rules.

## Test/Build Signals
The file is compile-only. It passes when the expected LSX rounding instructions and replication setup appear, while `nearbyint` still calls out and `rint` uses scalar `frint`.
