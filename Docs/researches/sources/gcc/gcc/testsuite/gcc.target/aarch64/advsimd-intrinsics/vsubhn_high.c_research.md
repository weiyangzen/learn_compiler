# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vsubhn_high.c

## Purpose
This file parameterizes a shared AdvSIMD arithmetic harness for `vsubhn_high`. It defines opcode-selection macros and expected vectors so the included template can exercise the narrowing, widening, or high-half subtraction family represented by this source.

## Important APIs/Data Structures
The notable items are `INSN_NAME`, `TEST_MSG`, the `expected` reference vectors, and the included template arm-neon-ref.h; compute-ref-data.h; vXXXhn_high.inc. The visible data structures are the per-width `VECT_VAR_DECL` arrays that define the expected post-intrinsic lane values. Headers/templates referenced: `<arm_neon.h>`; `"arm-neon-ref.h"`; `"compute-ref-data.h"`; `<cstdint>`; `<stdint.h>`; `"vXXXhn_high.inc"`. Key macros: `INSN_NAME`; `TEST_MSG`.

## Control Flow
There is almost no local control flow. The source defines the macro contract and reference data, then relies on the included template to allocate vectors, execute the intrinsic family, and check results against the provided arrays.

## Dependencies
Dependencies are `<arm_neon.h>`, `arm-neon-ref.h`, `compute-ref-data.h`, and the named `.inc` template. `vsubhn_high.c` also carries an AArch32 skip because the high-half intrinsic family is AArch64-only. Local integration files named by this source: `arm-neon-ref.h`; `compute-ref-data.h`; `vXXXhn_high.inc`. DejaGnu target filters make the test architecture-sensitive.

## Integration Points
These files integrate into the directory's template-based arithmetic harness. Their main responsibility is specifying which intrinsic family is under test and what exact values the shared driver should consider correct.

## Risks
Most behavior is indirect through the included template, so failures can come from template drift as well as from the intrinsic lowering itself. The expected vectors are compact, which makes accidental width or sign mismatches hard to diagnose from the file alone.

## Test/Build Signals
Target/options gates: `/* { dg-skip-if "" { arm*-*-* } } */`.
