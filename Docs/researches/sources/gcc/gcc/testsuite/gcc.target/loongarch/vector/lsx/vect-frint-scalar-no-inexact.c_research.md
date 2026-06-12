# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/vect-frint-scalar-no-inexact.c

## Purpose
This file checks scalar floating rounding builtins when `-fno-fp-int-builtin-inexact` is in force. It verifies that GCC avoids LSX rounding instructions for operations that are not allowed to raise inexact and instead calls the corresponding library functions.

## Important APIs/Data Structures
The file includes `vect-frint-scalar.c`, which provides the actual builtin wrappers. The key harness expectations are PLT branches to `ceil`, `ceilf`, `floor`, `floorf`, `trunc`, `truncf`, `roundeven`, `roundevenf`, `nearbyint`, and `nearbyintf`, plus plain scalar `frint.s` and `frint.d` for `rint`.

## Control Flow
There is no local executable code; all function bodies come from the included source file. This wrapper changes only compiler options and expected codegen behavior.

## Dependencies
The file depends on `vect-frint-scalar.c` and the testsuite harness. It is compiled with `-O2 -mlsx -fno-fp-int-builtin-inexact -mcmodel=normal`.

## Integration Points
This test checks the interaction between front-end builtin semantics, floating-point exception policy, and target-specific lowering. It ensures LSX is not used in contexts where the option semantics require library calls instead.

## Risks
Because it relies on the included file, any change to the shared implementation affects both this wrapper and the inexact-enabled variant. The test is also tightly coupled to branch-to-PLT codegen shape.

## Test/Build Signals
The pass condition is compile-time assembly inspection. The relevant builtins must lower to library calls, while `rint` still uses scalar `frint.s` and `frint.d`.
