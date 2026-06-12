# Chunk Research: chunk_c2b3d901d179_0002

Source path: `sources/linux/arch/m68k/ifpsp060/src/fpsp.S`  
Line range: 7888-16686

## Scope and Position

This chunk is a large middle slice of the Motorola 68060 floating-point software package assembly. It starts inside the tail of a preceding `sinh` implementation, then covers many exported transcendental, arithmetic, operand-class dispatch, exception-result, and helper routines. It ends at the beginning of the IEEE-aware `_fdbcc` predicate section, so the decrement/branch completion code and the remaining aware predicates are cross-chunk references.

The code assumes the global FPSP stack/frame layout used throughout `fpsp.S`: `%a6` points at the exception frame/scratch area, `%a0` usually points at the source operand, `%a1` at the destination operand, `STAG(%a6)` and `DTAG(%a6)` classify operands, and `USER_FPSR(%a6)`, `FPCR_ENABLE(%a6)`, and `FPSR_CC(%a6)` hold emulated user-visible state.

## APIs and Entry Points

### Transcendental kernels

This chunk exports normalized and denormalized implementations for:

- `ssinhd`: denormalized sinh, branches to `t_extdnrm`.
- `stanh`, `stanhd`: hyperbolic tangent. `stanh` splits small, usual, large, and huge ranges; `stanhd` returns denormalized input through `t_extdnrm`.
- `slogn`, `slognd`, `slognp1`, `slognp1d`: natural logarithm and log1p. They use polynomial/table methods and special denormalized normalization paths.
- `satanh`, `satanhd`: inverse hyperbolic tangent, implemented via `lognp1` for `|x| < 1`, infinity for `|x| == 1`, and invalid operation for `|x| > 1`.
- `slog10`, `slog10d`, `slog2`, `slog2d`: base-10 and base-2 log wrappers around the natural-log kernels. `slog2` has a power-of-two fast path.
- `stwotox`, `stwotoxd`, `stentox`, `stentoxd`: `2**x` and `10**x`, using argument reduction to table entries for `2**(j/64)` plus polynomial `exp(r)`.
- `smovcr`: ROM constant load/rounding by offset in `%d1`.
- `sscale`: FPU scale operation.
- `smod`, `srem`: floating-point modulo and IEEE remainder.

These kernels rely on constants and coefficient tables defined in this chunk, including log polynomial coefficients, `LOGTBL`, inverse log constants, exponential coefficients, `TEXPTBL`, ROM constant result tables for `smovcr`, and small helper constants such as `qnan`, `Scale`, and `ppiby2/mpiby2`.

### Transcendental exception and constant helpers

The chunk exports a support layer used by the transcendental kernels and operand dispatch:

- `t_dz`, `t_dz2`, `t_operr`: synthesize divide-by-zero infinity or invalid-operation QNaN results and set `USER_FPSR`.
- `t_resdnrm`, `t_extdnrm`: return extended denormalized results and optionally create EXOP in `%fp1` when underflow/inexact is enabled.
- `t_unfl`, `t_unfl2`, `t_ovfl_sc`, `t_ovfl`, `t_ovfl2`: default underflow/overflow result generation, with sign handling and EXOP creation.
- `t_catch`, `t_catch2`: use `fsave` to detect a final hardware underflow/overflow/unsupported exception and route into `fgen_except`; otherwise merge hardware FPSR into `USER_FPSR`.
- `t_inx2`, `t_pinx2`, `t_minx2`: set inexact and condition-code results.
- `src_zero`, `dst_zero`, `ld_pzero`, `ld_mzero`, `src_inf`, `dst_inf`, `ld_pinf`, `ld_minf`, `src_one`, `ld_pone`, `ld_mone`, `spi_2`, `ld_ppi2`, `ld_mpi2`, `szr_inf`, `sopr_inf`, `setoxm1i`: common signed zero/infinity/one/pi-over-two result helpers.
- `ssincosz`, `ssincosi`, `ssincosqnan`, `ssincossnan`, `sto_cos`: special `fsincos` support, including storing the cosine half into the destination FP register selected by `EXC_CMDREG`.

### Operand-class dispatch

This chunk contains the decoded operation entry points for many unsupported FPU operations:

- Monadic/transcendental dispatchers: `fsinh`, `flognp1`, `fetoxm1`, `ftanh`, `fatan`, `fasin`, `fatanh`, `fsine`, `ftan`, `fetox`, `ftwotox`, `ftentox`, `flogn`, `flog10`, `flog2`, `fcosh`, `facos`, `fcos`, `fgetexp`, `fgetman`, `fsincos`.
- Dyadic dispatchers: `fmod`, `frem`, `fscale`.
- Special dyadic source/destination type handlers: `smod_sdnrm`, `smod_snorm`, `smod_szero`, `smod_sinf`, `srem_snorm`, `srem_sdnrm`, `srem_szero`, `srem_sinf`, `sscale_snorm`, `sscale_sdnrm`, `sscale_szero`, `sscale_sinf`, `sop_sqnan`, `sop_ssnan`, `dst_snan`, `dst_qnan`, `src_snan`, `src_qnan`.

Most of these dispatchers read `STAG(%a6)` and/or `DTAG(%a6)`, compare against `ZERO`, `INF`, `DENORM`, `QNAN`, and `SNAN`, then branch either to the normalized kernel, a denormalized kernel, a fixed-result helper, or a NaN/operand-error helper.

### Core arithmetic emulation

The chunk exports software emulation for FPU operations, including single/double precision variants:

- Move: `fin`, `fsin`, `fdin`.
- Multiply: `fmul`, `fsmul`, `fdmul`.
- Divide: `fdiv`, `fsdiv`, `fddiv`.
- Negate/absolute: `fneg`, `fsneg`, `fdneg`, `fabs`, `fsabs`, `fdabs`.
- Test/integer conversion: `ftst`, `fint`, `fintrz`.
- Compare: `fcmp`.
- Single-precision operation forms: `fsglmul`, `fsgldiv`.
- Add/subtract: `fadd`, `fsadd`, `fdadd`, `fsub`, `fssub`, `fdsub`.
- Square root: `fsqrt`, `fssqrt`, `fdsqrt`.

These routines use hardware FP instructions after pre-scaling operands into safe exponent ranges, then reconstruct the original exponent or synthesize the proper exception result.

### Scaling and NaN/error helpers

The lower part exports shared arithmetic helpers:

- `addsub_scaler2`: copies source/destination to `FP_SCR0/FP_SCR1`, scales the larger exponent to a safe exponent, and returns the scale amount.
- `scale_to_zero_src`, `scale_to_zero_dst`: set the scratch operand exponent to `0x3fff`, normalize denormals through `norm`, and return the scaling delta.
- `scale_sqrt`: chooses `0x3ffe` or `0x3fff` as the safe exponent based on parity for square-root scaling.
- `res_qnan`, `res_snan`, `res_qnan_1op`, `res_snan_1op`: select source or destination NaN, quiet SNANs by setting bit 6 in the mantissa high word, and set `USER_FPSR` NaN/SNAN/AIOP/negative bits.
- `res_operr`: returns the default QNaN for operand-error cases.

### `_fdbcc` partial implementation

The chunk starts `_fdbcc`, saves the displacement in `L_SCR1(%a6)`, installs stacked condition codes into the real `%fpsr`, dispatches through `tbl_fdbcc`, and implements all nonaware and miscellaneous predicates through `fdbcc_sneq`. The aware-test section begins at the final lines but is not present in this chunk.

## Control Flow

The transcendental functions use range classification followed by branches to polynomial or table-reconstruction paths. For example, `stanh` stores the input sign in `SGN`, compares `|x|` to thresholds, uses `setoxm1` for the usual expm1 formulation, calls `setox` for larger finite values, and routes huge or denormalized results through constant/denormal helpers. `slogn` and `slognp1` share re-entry labels (`LP1CONT1`, `LP1CONT2`) so `log1p` can reuse log polynomial reconstruction after setting up `k`, `Y-F`, and the reciprocal table address. `stwotox` and `stentox` both fall into `expr`, which reconstructs `2**M * 2**(j/64) * exp(r)` from table factors and a polynomial.

`smod`/`srem` implement an integer-like normalized mantissa loop. They strip operand signs, normalize denormals with bit scanning, compute exponent difference `L`, iterate subtract/double steps to build quotient bits, then post-process modulo versus IEEE remainder tie cases. The quotient byte is stored in `FPSR_QBYTE(%a6)`, and final rounding/underflow is caught by `t_catch2`.

Arithmetic emulation follows a repeated template:

1. Build an operand-type index from `DTAG << 3 | STAG` and dispatch special cases via a local 48-entry table.
2. Copy source/destination operands into scratch slots.
3. Scale exponents with `scale_to_zero_src`, `scale_to_zero_dst`, `addsub_scaler2`, or `scale_sqrt`.
4. Execute the matching hardware FP instruction under `L_SCR3` FPCR with `%fpsr` cleared.
5. Merge hardware status into `USER_FPSR`.
6. Compare reconstructed exponent against precision-specific overflow/underflow thresholds.
7. For normal results, insert the original-scale exponent and return `%fp0`.
8. For exceptional results, use `unf_res`, `unf_res4`, or `ovf_res`; if enabled by `FPCR_ENABLE`, also create EXOP in `%fp1` with a `0x6000` bias adjustment.

`fgen_except` is the bridge from a caught final hardware exception back into these arithmetic routines. It classifies unsupported data as `DENORM`, writes `%fp0` into `FP_DST(%a6)`, points `%a0` at the fsave source operand and `%a1` at `FP_DST`, and calls `fmul`, `fadd`, or `fin` based on the last-op code in `%d1`.

`_fdbcc` dispatches predicates to routines that use matching `fb*` instructions against a staged `%fpsr`. True predicates generally return without changing the counter. False predicates branch to `fdbcc_false`, which is outside this chunk. Predicates that can observe NaN set `bsun_mask|aiop_mask` in `USER_FPSR(%a6)` and branch to `fdbcc_bsun` if the BSUN enable bit is set.

## State and Data

Important mutable state visible in this chunk:

- `%fp0`: primary result for nearly all entry points.
- `%fp1`: EXOP result or secondary/cosine result for selected routines.
- `%a0`, `%a1`: source/destination operand pointers; several helpers temporarily repoint them to `FP_SCR0`, `FP_SCR1`, or stack/constant data.
- `L_SCR1`, `L_SCR2`, `L_SCR3`: local scratch for adjustment exponents, signs, saved round mode/precision, quotient/sign flags, and fdbcc displacement.
- `FP_SCR0`, `FP_SCR1`: scratch extended-precision operands used for scaled source/destination copies and EXOP construction.
- `USER_FPSR(%a6)`: accumulated exception and condition-code state, updated with masks such as `unfinx_mask`, `ovfl_inx_mask`, `opnan_mask`, `dzinf_mask`, `nan_mask`, `snan_mask`, and `bsun_mask`.
- `FPSR_CC(%a6)`: condition-code byte updated by fixed-result helpers, arithmetic results, compare/test paths, and `_fdbcc` predicate checks.
- `FPSR_QBYTE(%a6)`: quotient byte set by `smod`/`srem`.
- `FPCR_ENABLE(%a6)`: controls whether overflow/underflow/inexact/BSUN produce enabled exceptional operands or branch to exception paths.
- `STAG(%a6)`, `DTAG(%a6)`: operand classifications that drive dispatch tables and denormal-specific scaling.
- `EXC_CMDREG(%a6)`: decoded command register; used by `sto_cos` to choose the cosine destination FP register and by `_fdbcc` to choose the predicate.

The code temporarily changes the real `%fpcr` and `%fpsr` to execute hardware operations safely. Most paths explicitly clear `%fpcr` afterward and OR saved hardware `%fpsr` bits into `USER_FPSR`; any missed clear would leak state into later emulation.

## Dependencies

Internal dependencies defined in this chunk include the polynomial/constant tables, operand dispatch tables, arithmetic dispatch tables, NaN helpers, result helpers, and scaling helpers. Cross-routine dependencies within the chunk are dense: `fsglmul` reuses `fmul_zero`, `fmul_inf_src`, and `fmul_inf_dst`; `fsgldiv` reuses `fdiv_zero_load`, `fdiv_inf_load`, and `fdiv_inf_dst`; most arithmetic routines call `unf_res`, `unf_res4`, `ovf_res`, `norm`, and the NaN/error helpers.

Unresolved external or cross-chunk references visible in this chunk:

- Earlier transcendental kernels and denormalized forms: `ssinh`, `ssin`, `ssind`, `scos`, `scosd`, `ssincos`, `ssincosd`, `stan`, `stand`, `satan`, `satand`, `sasin`, `sasind`, `sacos`, `sacosd`, `scosh`, `scoshd`, `setoxm1`, `setoxm1d`, `setox`, `setoxd`, `sgetexp`, `sgetexpd`, `sgetman`, `sgetmand`.
- Shared result/scaling helpers not defined in this line range: `norm`, `ovf_res`, `unf_res`, `unf_res4`.
- Register-access helpers for `_fdbcc`: `fetch_dreg`, `store_dreg_l`, and the actual `fdbcc_false` / `fdbcc_bsun` implementations.
- Remaining `_fdbcc` IEEE-aware predicate routines named in `tbl_fdbcc`: `fdbcc_ogt`, `fdbcc_oge`, `fdbcc_olt`, `fdbcc_ole`, `fdbcc_ogl`, `fdbcc_or`, `fdbcc_un`, `fdbcc_ueq`, `fdbcc_ugt`, `fdbcc_uge`, `fdbcc_ult`, `fdbcc_ule`.
- Assembler/layout macros and symbols: `LOCAL_*`, `SRC_*`, `DST_*`, `FP_SRC`, `FP_DST`, `FP_SCR*`, `FTEMP_EX`, `EXC_FP*`, masks, tag constants, operation constants, rounding-mode constants, `mantissalen`, `swbeg`, and `global`.

## Risks and Edge Cases

- The chunk begins and ends mid-logical flow. The `ssinhd` entry follows code from a prior `sinh` path, and `_fdbcc` is incomplete at the end of the chunk.
- Many routines depend on exact Motorola 68k FPSP frame offsets and condition-code bit meanings. Small layout or mask mistakes would silently corrupt exception status.
- Arithmetic paths deliberately execute hardware FP operations with temporary `%fpcr` and `%fpsr`; incorrect restoration or missing status merge can leak host FPU state or drop user-visible exception bits.
- Overflow/underflow boundary cases are intricate. Several paths rerun operations with round-to-zero to distinguish a true underflow from a rounded-up minimum-normal result, and the comparisons differ by operation and precision.
- Denormal handling is fragile. Helpers often force the integer bit, normalize mantissas, or apply `0x6000` EXOP bias adjustments; these assumptions must match `norm` and the exception-frame format.
- `smod`/`srem` use integer registers and manual quotient construction; the tie-to-even and quotient-byte behavior depends on preserving `%d3`, `SignX`, `SignQ`, and `Sc_Flag`.
- NaN handling differs by operation. `fcmp` explicitly clears the negative condition bit after `res_qnan`/`res_snan`, unlike general result helpers.
- `sto_cos` writes to either saved exception-frame FP registers or live `%fp2`-`%fp7`, depending on destination number. This is a side-effectful path that depends on correct decoded command bits.
- `_fdbcc` sets BSUN/AIOP for selected NaN predicate outcomes and may branch to missing `fdbcc_bsun`. Correct behavior depends on later chunk code completing enabled-exception and counter-update logic.

## Unresolved Cross-Chunk Questions

- How do earlier decoder routines initialize `STAG`, `DTAG`, `FP_SRC`, `FP_DST`, `%a0`, `%a1`, `%d0`, and `%a6` before entering the dispatchers in this chunk?
- Do `unf_res`, `unf_res4`, `ovf_res`, and `norm` preserve all registers expected by the callers here, especially `%d0`, `%d1`, `%d2`, `%a0`, and scratch memory?
- Where is `tbl_unsupp` consumed, and what validation ensures command-extension bits never index reserved table entries that point back to `tbl_unsupp`?
- How do the remaining `_fdbcc` aware predicates and `fdbcc_false` update the data register counter and stacked PC, and how do they signal `SPCOND_FLG` for enabled BSUN?
- Are assembler macro definitions for `swbeg`, `global`, and the `set` aliases consistent across all supported toolchains for the Linux m68k build?
