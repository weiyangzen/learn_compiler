# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vzip.c

## Purpose
This AdvSIMD shuffle test validates `vzip` across narrow and wide vectors. The file encodes expected lane rearrangements for integer, unsigned, polynomial, and floating-point inputs and then delegates execution to a shared shuffle harness.

## Important APIs/Data Structures
The main APIs are `<arm_neon.h>`, the `VZIP/VZIPQ` intrinsic family, the `expected` reference vectors defined in this file, and the harness include `vshuffle.inc`. The important data structures are the per-type expected arrays that describe the post-shuffle lane ordering. Headers/templates referenced: `<arm_neon.h>`; `"arm-neon-ref.h"`; `"compute-ref-data.h"`; `"vshuffle.inc"`. Key macros: `INSN_NAME`; `TEST_MSG`.

## Control Flow
Control enters through the shared harness pulled in at the end of the file. This source contributes the opcode selector macros and the reference data; the included harness is expected to load vectors, execute the chosen intrinsic family, and compare actual results with these expectations.

## Dependencies
It depends on `<arm_neon.h>`, `arm-neon-ref.h`, `compute-ref-data.h`, and the included `vshuffle.inc` template. FP16 and MFLOAT8 participation is mediated by compile-time guards in the file body. Local integration files named by this source: `arm-neon-ref.h`; `compute-ref-data.h`; `vshuffle.inc`.

## Integration Points
The integration point is the macro contract consumed by `vshuffle.inc`: this file sets `INSN_NAME`/`TEST_MSG` and publishes the expected vectors, while the shared harness supplies the reusable execution logic used by sibling shuffle tests.

## Risks
The biggest risk is the implicit contract with `vshuffle.inc`; renaming macros or changing expected-array shapes will break the test harness. The reference tables are also brittle to any change in the intended lane ordering semantics.

## Test/Build Signals
The file has little or no local DejaGnu metadata; its role is mainly as a helper/include body consumed by other tests.
