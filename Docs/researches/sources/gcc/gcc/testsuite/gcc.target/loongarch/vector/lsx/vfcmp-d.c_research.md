# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/vfcmp-d.c

## Purpose
This file checks mapping of double-precision IEC 60559 comparison operations to LSX vector floating compare instructions. It is the double-width specialization of the generic comparison body in `vfcmp-f.c`.

## Important APIs/Data Structures
The file defines `F double` and `I long long`, then includes `vfcmp-f.c`, which creates vector types and comparison functions. The important test mechanism is `check-function-bodies`, supported by detailed regex comments that specify required `vfcmp.*.d` instruction sequences for each function.

## Control Flow
All executable control flow comes from the included `vfcmp-f.c`: direct vector compares for signaling predicates and lane-by-lane loops using `__builtin_isless`, `__builtin_isunordered`, and related builtins for quiet predicates. This wrapper only changes the element type and expected instruction suffixes.

## Dependencies
The file depends on `vfcmp-f.c` and the testsuite regex body checker. It is compiled with `-O2 -mlsx -fno-vect-cost-model`.

## Integration Points
This test ties together C23/IEC comparison semantics, GCC builtin lowering, and LSX backend compare instruction selection for double-precision vectors. It is also part of a paired float/double validation strategy built through include-time specialization.

## Risks
Function-body regex checks are tightly coupled to exact instruction order and register movement patterns. A semantically identical but structurally different assembly sequence could fail the test.

## Test/Build Signals
The file is compile-only. It passes when `check-function-bodies` matches the documented `vfcmp.*.d` patterns for all generated functions.
