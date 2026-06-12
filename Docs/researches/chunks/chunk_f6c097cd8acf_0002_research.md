# Chunk Research: chunk_f6c097cd8acf_0002

Source path: `sources/linux/arch/m68k/ifpsp060/src/fplsp.S`
Line range: 9823-10980

## Overview

This chunk covers late shared support code for the Motorola 68060 floating-point library support package. It starts in the comment block for divide-by-zero transcendental exception helpers, then defines exception synthesis routines, fixed-result helpers for NaN/zero/infinity/one/pi-over-two cases, thin wrappers around native 68060 FPU operations, special-case dispatch for `fmod`, `frem`, and `fscale`, and mantissa normalization utilities.

The code is assembly-level glue around the package-local exception frame pointed to by `%a6`, source and destination extended operands pointed to by `%a0` and `%a1`, and the 680x0 floating-point registers. Most routines return in `%fp0`, update `USER_FPSR` or its condition-code subfields, and sometimes install `USER_FPCR` into `%fpcr` to deliberately generate a hardware exception for the operating system to observe.

## APIs

- `t_dz` and `t_dz2` handle divide-by-zero results for transcendental emulation. `t_dz` derives the result sign from `SRC_EX(%a0)`; `t_dz2` enters the negative-infinity path directly. If DZ is disabled, they return signed infinity in `%fp0`; if enabled, they restore saved `%fp0` from `EXC_FP0(%a6)` and use `%fp1 / 0` to create the event.
- `t_operr` handles operand-error exceptions. With OPERR disabled it returns the local `qnan` constant in `%fp0`; with OPERR enabled it restores saved `%fp0`, saves `%fp2`, computes `+INF * 0` in `%fp2`, then restores `%fp2`.
- `t_unfl` and `t_unfl2` synthesize underflow by multiplying tiny extended constants. `t_unfl` branches by source sign; `t_unfl2` forces the negative path.
- `t_ovfl`, `t_ovfl2`, and `t_ovfl_sc` synthesize overflow by multiplying huge extended constants. `t_ovfl_sc` is the `fscale` variant and preserves/derives `INEX2` based on destination precision and lost mantissa bits.
- `t_catch`, `t_catch2`, `t_inx2`, `t_pinx2`, and `t_minx2` merge the live `%fpsr` into `USER_FPSR` and optionally synthesize an inexact event by adding `pls_tiny` to `+1` in `%fp1`. `t_inx2` uses floating condition branches to select positive, negative, or zero handling.
- `t_extdnrm` and `t_resdnrm` move a denormal input to `%fp0` under the user's FPCR and merge the resulting `%fpsr`; `t_extdnrm` additionally ORs in underflow/inexact masks.
- `sto_cos` is an fsincos hook that returns immediately because `%fp0` and `%fp1` already contain sine/cosine results.
- `dst_qnan` and `src_qnan` force `%fp0` to the destination or source QNaN and set `FPSR_CC` to NaN, including the negative condition bit when the operand sign byte is negative.
- `_fadds_`, `_faddd_`, `_faddx_`, `_fsubs_`, `_fsubd_`, `_fsubx_`, `_fmuls_`, `_fmuld_`, `_fmulx_`, `_fdivs_`, `_fdivd_`, `_fdivx_`, `_fabss_`, `_fabsd_`, `_fabsx_`, `_fnegs_`, `_fnegd_`, `_fnegx_`, `_fsqrts_`, `_fsqrtd_`, `_fsqrtx_`, `_fints_`, `_fintd_`, `_fintx_`, `_fintrzs_`, `_fintrzd_`, and `_fintrzx_` expose direct native FPU operations for single, double, and extended arguments laid out on the stack.
- `src_zero`, `dst_zero`, `ld_pzero`, `ld_mzero`, `src_inf`, `dst_inf`, `ld_pinf`, `ld_minf`, `szr_inf`, `sopr_inf`, `setoxm1i`, `src_one`, `ld_pone`, `ld_mone`, `spi_2`, `ld_ppi2`, and `ld_mpi2` are fixed-result helpers used by transcendental special cases.
- `ssincosz`, `ssincosi`, and `ssincosqnan` support `fsincos` zero, infinity, and QNaN cases, setting `%fp1` for cosine and routing `%fp0` through the common result/exception helpers.
- `smod_sdnrm`, `smod_snorm`, `smod_szero`, `smod_sinf`, `srem_sdnrm`, `srem_snorm`, `srem_szero`, and `srem_sinf` dispatch special source/destination type combinations to `smod`, `srem`, `t_operr`, `dst_qnan`, `smod_zro`/`srem_zro`, or `smod_fpn`/`srem_fpn`.
- `sscale_snorm`, `sscale_sdnrm`, `sscale_szero`, and `sscale_sinf` dispatch `fscale` special cases to `sscale`, `dst_zero`, `dst_inf`, `dst_qnan`, or `t_operr`.
- `sop_sqnan` selects destination QNaN over source QNaN when both operands are visible.
- `norm` normalizes the mantissa of an extended-precision operand in memory and returns the left-shift count in `%d0`.
- `unnorm_fix` converts an unnormalized extended-precision operand in memory into a normalized, denormalized, or zero encoding and returns the corresponding operand tag in `%d0`.

## Control Flow

Exception helpers follow a common pattern: set software-visible FPSR bits first, check the relevant enable bit in `FPCR_ENABLE(%a6)`, and either return the architectural default result or deliberately perform a floating operation that raises the enabled exception. Divide-by-zero uses signed `1 / 0`; operand error uses `+INF * 0`; underflow and overflow use tiny or huge extended constants. The enabled-exception paths preserve the logical result by restoring `%fp0` from the saved exception frame or by using a scratch FP register to trigger the exception.

Overflow and underflow helpers also refresh condition codes from `%fpsr`: they move `%fpsr` to `%d0`, rotate it by 8, and store the low byte to `FPSR_CC(%a6)`. The negative overflow path ORs in the negative bit before storing condition codes. `t_ovfl_sc` has additional control flow for `fscale`: it inspects rounding precision bits from `%d0`, copies a denormal destination into `FP_SCR0`, calls `norm`, then checks precision-specific discarded mantissa bits before deciding whether to set `INEX2`.

Inexact handling is shared by `t_catch`, `t_catch2`, and the explicit `t_*inx2` helpers. `t_catch2` branches directly into `inx2_work`; `t_catch` falls through the header into `t_inx2`. `t_inx2` tests the current floating result with `fblt` and `fbeq`, then routes to negative, zero, or positive inexact handling. If `INEX2` is not enabled, `inx2_work` returns after updating software FPSR state; otherwise it installs `USER_FPCR` and uses `%fp1` to create the inexact event.

The fixed-result helpers are mostly sign tests and tail branches. Source-based helpers test `SRC_EX(%a0)`; destination-based helpers test `DST_EX(%a1)`. The final loaders materialize IEEE single-precision encodings for zero, infinity, and one into `%fp0` and update `FPSR_CC`. The pi-over-two helpers load extended constants and then branch to inexact helpers because the literal result should accrue `INEX2`.

The native-operation wrappers are straight-line ABI adapters. Single and double binary wrappers temporarily clear `%fpcr` for the first load, restore the original `%fpcr`, then execute the arithmetic operation with the source stack operand. Extended binary wrappers load the destination with `fmovm.x` and operate on the second extended operand. Unary wrappers execute the corresponding FPU instruction directly from the stack argument.

The `fmod`/`frem`/`fscale` special-case dispatchers are type-tag decision trees driven by `DTAG(%a6)` while the source tag is encoded by the entry point name. Normal and denormal destination cases route to the main computational routines; zero, infinity, and NaN combinations route to result helpers or `t_operr`. Shared `smod_zro`/`srem_zro` computes `FPSR_QBYTE` sign from source XOR destination signs and returns signed zero based on the destination. Shared `smod_fpn`/`srem_fpn` computes the quotient-byte sign, then either handles denormal destination via `t_resdnrm` or returns the destination value with condition code sign fixup.

`norm` uses `bfffo` to find the first set bit in the high mantissa word. If the high word is nonzero, it left-shifts the high and low words together, bringing upper low-word bits into the high word with `bfextu`. If the high word is zero, it scans the low word, shifts it into the high word, clears the low word, and adds 32 to the returned shift distance.

`unnorm_fix` first determines how far the mantissa would need to shift for full normalization. If both mantissa words are zero, it preserves only the sign bit in the exponent and returns `ZERO`. Otherwise it compares the shift count against the unbiased exponent. If the adjusted exponent can remain positive, it updates the exponent, calls `norm`, and returns `NORM`. If the exponent would underflow to zero, it shifts only enough to create a denormal mantissa, clears the exponent magnitude, and returns `DENORM`.

## State

- `%a6` points at the package local frame containing `USER_FPSR`, `USER_FPCR`, `FPCR_ENABLE`, `FPSR_CC`, `FPSR_QBYTE`, `DTAG`, saved `%fp0` at `EXC_FP0`, and scratch extended operands such as `FP_SCR0`.
- `%a0` is normally the source operand pointer for source-special-case helpers and exception sign checks. Some paths temporarily repoint it, such as `t_ovfl_sc` using `FP_SCR0(%a6)` and `smod_fpn` using `DST(%a1)` before calling `t_resdnrm`.
- `%a1` is the destination operand pointer for destination-special-case helpers and dyadic special-case dispatch.
- `%fp0` is the primary return/result register. `%fp1` is used as source/cosine result scratch and as an inexact/DZ trigger scratch. `%fp2` is temporarily used by `t_operr` and is explicitly saved/restored.
- `%d0` carries FPCR mode/precision into several helpers, receives `%fpsr` snapshots, and is the return tag or shift count for `norm`/`unnorm_fix`. `%d1` is used for precision, type-tag, exponent, and sign scratch. `norm` saves/restores `%d2` and `%d3`.
- `USER_FPSR` is updated with condition-code masks (`neg_mask`, `inf_mask`, `nan_mask`, `z_bmask`) and exception/accrued exception masks (`dzinf_mask`, `opnan_mask`, `unfinx_mask`, `ovfinx_mask`, `inx2a_mask`, `ovfl_inx_mask`).
- Local constants in this chunk include huge/tiny extended operands, the QNaN constant from the immediately preceding lines, and `ppiby2`/`mpiby2` extended pi-over-two literals.

## Dependencies

- The chunk depends on frame-offset and bit-mask definitions earlier in the file: `SRC_EX`, `DST_EX`, `DST`, `SRC`, `LOCAL_*`, `FTEMP_*`, `FP_SCR0_*`, `USER_FPSR`, `FPCR_ENABLE`, `FPSR_CC`, `FPSR_QBYTE`, `EXC_FP0`, operand tags (`NORM`, `ZERO`, `INF`, `QNAN`, `DENORM`), and exception masks/bits.
- It calls or branches to computational routines defined outside this chunk: `smod`, `srem`, and `sscale` are earlier main implementations for modulo, remainder, and scale.
- It depends on `qnan`, which is defined just before the requested range at line 9818, although the constant is referenced inside this chunk by `t_operr` and `ssincosi`.
- It calls the local `norm` helper from `t_ovfl_sc` and `unnorm_fix`; `norm` must preserve `%d2/%d3` because callers rely on their values.
- It depends on 680x0/68881-style FPU and bitfield instructions: `fmov`, `fmovm.x`, `fadd`, `fsub`, `fmul`, `fdiv`, `fabs`, `fneg`, `fsqrt`, `fint`, `fintrz`, floating conditional branches, `bfffo`, and `bfextu`.
- Native wrappers depend on a stack calling convention where return address is at `(%sp)`, single/double unary arguments begin at `0x4(%sp)`, binary single/double wrappers account for the temporary saved `%fpcr`, and extended binary operands are laid out at `0x4(%sp)` and `0x10(%sp)`.
- Correct exception logging depends on the operating system trap path observing hardware exceptions caused after `USER_FPCR` is loaded into `%fpcr`.

## Risks

- The requested range begins inside a comment block and relies on the immediately preceding `qnan` definition. A reader using only this chunk might miss that `qnan(%pc)` is local data, not an external symbol.
- Several routines intentionally trigger hardware floating-point exceptions as a side effect. Reordering the software FPSR updates, FPCR restore, or scratch-register operation can change whether the OS sees DZ, OPERR, OVFL, UNFL, or INEX.
- Enabled-exception paths must not corrupt the logical result. `t_dz` and `t_operr` restore saved `%fp0`; inexact and divide-by-zero use `%fp1`; operand error uses saved/restored `%fp2`. Any scratch register change needs the same preservation discipline.
- `t_ovfl_sc` mutates `%a0` to point at `FP_SCR0` while using saved/restored register masks. Its precision test depends on the exact `%d0` FPCR encoding and on mantissa bit positions for single and double precision.
- Condition-code updates mix byte-sized stores with longword masks. The negative overflow path uses `ori.b &neg_mask,%d0`; because `neg_mask` is a longword-valued constant whose low byte is zero in the definitions, this may be assembler-syntax dependent or inherited source behavior that should be treated carefully before refactoring.
- Native single-precision binary wrappers appear to load and operate from `0x8(%sp)` both times after saving/restoring `%fpcr`, while double wrappers load from `0x8(%sp)` and operate on `0xc(%sp)`. This may reflect the intended ABI layout after stack push/pop, but it is sensitive to call-frame assumptions.
- `norm` assumes at least one mantissa word is nonzero. If called with both `FTEMP_HI` and `FTEMP_LO` zero, the `norm_lo` path's `bfffo`/shift behavior may be undefined or assembler/CPU-specific; `unnorm_fix` guards against this before calling `norm`.
- `unnorm_fix` implements exponent/mantissa repair with bitfield extraction and left shifts. Off-by-one changes around `cmp.w %d0,%d1` or the `exp <= 32` split can misclassify unnormalized operands as normalized, denormal, or zero.
- The special-case dispatchers depend on source entry point naming to encode the source tag. Jumping to the wrong `smod_*`, `srem_*`, or `sscale_*` entry can silently select a different IEEE exception/result rule.

## Unresolved Cross-Chunk References

- The operand tagging routine immediately before this chunk calls `unnorm_fix`; its full classification logic and the `qnan` data definition begin before line 9823.
- The definitions of all frame offsets, operand tags, exception masks, and FPCR/FPSR bit numbers are earlier in the file.
- Main implementations for `smod`, `srem`, and `sscale` are outside this range, so this chunk only shows special-case routing around those algorithms.
- Higher-level transcendental entry points that call `t_dz`, `t_operr`, `t_unfl`, `t_ovfl`, `t_inx2`, and the fixed-result helpers are outside this chunk.
- The OS-level exception frame contract for `EXC_FP0`, `USER_FPCR`, and `USER_FPSR`, plus any C/assembly ABI declarations for the native wrappers, are outside this slice.
