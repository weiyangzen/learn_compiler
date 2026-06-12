# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/sudot_za32_s8_vg1x2.c

## Purpose
This file covers the mixed signed/unsigned SME2 dot-product accumulate forms that feed 32-bit ZA rows from `svint8x2_t` sources. It checks both tuple-versus-tuple accumulation and the single-vector variant, while also verifying the required `svreinterpret_u8` path used to present one operand as unsigned bytes.

## Important APIs/Data Structures
- Macro harness: `TEST_ZA_XN`, `TEST_ZA_SINGLE`, `TEST_ZA_SINGLE_Z15`.
- Core intrinsics: `svsudot_za32_s8_vg1x2`, `svreinterpret_u8`, `svsudot_za32_vg1x2`, `svsudot_single_za32_s8_vg1x2`.
- Data structures: `svint8x2_t`, `svint8_t`.
- `svreinterpret_u8` is semantically important here because the file is checking the overloaded API boundary between signed tuple inputs and unsigned byte interpretation.

## Control Flow
The first half of the file uses `TEST_ZA_XN` wrappers for tuple-versus-tuple accumulation. Those cases cover row selectors `0`, direct W registers, offsets such as `+1`, `+2`, `+4`, `+7`, `+8`, and `-1`, plus aligned and intentionally awkward tuple starts. The second half switches to `TEST_ZA_SINGLE` wrappers for the single-vector form and repeats the row-selector stress with scalar-vector operands, including the dedicated `z15` save/restore case and a `z16` move-into-low-register case. The assembly comments show why this file matters: some wrappers expect `usdot` for tuple-pair lowering while the single-vector wrappers expect `sudot`, so the test is simultaneously checking instruction selection and operand reinterpretation.

## Dependencies
The file includes only `test_sme2_acle.h`, but it depends heavily on the helper macros and on the ACLE overload set for `svsudot_za32_*`, `svsudot_single_za32_*`, and `svreinterpret_u8`. No runtime support is required.

## Integration Points
This file sits at an especially sensitive integration point: overload resolution, signedness reinterpretation, tuple grouping, and ZA accumulator instruction choice all have to line up. It therefore acts as a regression detector for frontend typing bugs that might still produce superficially valid AArch64 assembly.

## Risks
The highest-risk area is the boundary between `sudot` and `usdot` expectations. If the compiler changes how it models signedness or tuple operand order, the assembly can switch mnemonic families. The register-group edge cases (`z23`, `z27`, `z28`, `z15`, `z16`) add another layer of fragility because different scratch-register choices can break the regex without changing semantics.

## Test/Build Signals
The only signal is assembly inspection under `check-function-bodies`; there is no runtime data path. A pass means GCC still preserves the intended mixed-signedness lowering across both tuple-pair and single-vector ZA accumulation forms.
