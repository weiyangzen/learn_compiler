## `sources/bpf-next/arch/m68k/ifpsp060/src/fplsp.S`

Partial chunk of the 68060 floating-point support package. This region is mostly exception/result helpers for transcendental emulation, plus a small set of native-op wrappers and operand normalization utilities.

**Purpose**
- `t_dz`/`t_dz2`, `t_operr`, `t_unfl`/`t_unfl2`, `t_ovfl`/`t_ovfl2`/`t_ovfl_sc`, `t_catch`/`t_catch2`, `t_inx2`/`t_pinx2`/`t_minx2`, `t_extdnrm`, `t_resdnrm` implement IEEE-style divide-by-zero, operand error, underflow, overflow, and inexact-result handling for emulated 68060 FP operations.
- Many handlers deliberately execute a real FP instruction (`fdiv`, `fmul`, `fadd`, `fmove`) after loading `USER_FPCR(%a6)` so the hardware exception machinery can log the event while preserving the intended result in `fp0`.
- The latter half provides result constructors (`src_zero`, `dst_inf`, `src_one`, `spi_2`, `dst_qnan`, `src_qnan`, etc.), special-case dispatch for `fsincos`, `fmod`, `frem`, `fscale`, and low-level mantissa repair (`norm`, `unnorm_fix`).

**Important symbols / configuration**
- State is read and written via frame offsets/macros such as `USER_FPSR(%a6)`, `FPSR_EXCEPT(%a6)`, `FPSR_CC(%a6)`, `FPSR_QBYTE(%a6)`, `FPCR_ENABLE(%a6)`, `USER_FPCR(%a6)`, `EXC_FP0(%a6)`, `SRC_EX(%a0)`, `DST_EX(%a1)`, `LOCAL_EX/HI/LO`, `FTEMP_EX/HI/LO`, `DTAG(%a6)`.
- Bit masks drive status synthesis: `dzinf_mask`, `neg_mask`, `opnan_mask`, `unfinx_mask`, `ovfinx_mask`, `ovfl_inx_mask`, `inx2a_mask`, `inex2_mask`, `nan_bmask`, `inf_bmask`, `z_bmask`, `neg_bmask`, plus tag values like `ZERO`, `INF`, `DENORM`, `QNAN`, `NORM`.
- Constants are embedded as extended/single values for controlled exception generation or canned returns: `pls_huge`, `mns_huge`, `pls_tiny`, `mns_tiny`, `ppiby2`, `mpiby2`.
- `_fadds_`/`_faddd_`/`_faddx_` through `_fintrzx_` are ABI-facing entry points that wrap native 68060 FP instructions and carefully clear/restore `fpcr` around operand loads for single/double formats.

**Dependencies and integration role**
- This code depends on a larger emulation framework supplying the stack/frame layout, operand tags, and external labels such as `smod`, `srem`, `sscale`, `qnan`.
- Integration is tight with OS/FPU exception recording: handlers often preserve the user-visible result (`EXC_FP0` restore, sign-specific canned values) while causing a side-effecting FP operation in another register (`fp1`/`fp2`).
- `t_ovfl_sc` is specialized for `fscale`; it calls `norm` on a scratch copy (`FP_SCR0`) to decide whether `INEX2` must be preserved based on rounding precision encoded in `%d0`.
- `norm` and `unnorm_fix` are utility routines for extended-precision mantissa normalization/repair, using `bfffo`/`bfextu` bitfield instructions and returning a corrected operand classification.

**Risks / sharp edges**
- Extremely ABI- and layout-sensitive: wrong offsets, tag encodings, or register expectations will silently corrupt FP state.
- Exception generation relies on exact hardware behavior of specific FP instructions (`±1 / 0`, `INF * 0`, tiny* tiny, huge* huge, `1 + tiny`); portability outside the intended 68060 FPU environment is effectively nil.
- Several helpers intentionally preserve only selected registers; callers must honor the implicit clobber contract (`fp1`, `fp2`, `%d0/%d1/%d2/%d3`, `%a0` in some paths).
- `t_catch*` and related paths merge live `%fpsr` back into `USER_FPSR`, so ordering matters; calling them at the wrong point would double-count or lose exception bits.
- `unnorm_fix` changes both exponent and mantissa in place; callers must not reuse the pre-fixed operand view.

**Study notes**
- Read this chunk as “result shaping + exception replay”: most routines first set software FPSR bits, then optionally trigger the matching hardware exception if enabled.
- Sign handling is centralized and simple: many entry points just inspect `SRC_EX` or `DST_EX` and branch to shared loaders like `ld_pzero`, `ld_minf`, `ld_mone`.
- The `smod_*`, `srem_*`, `sscale_*`, `sop_sqnan`, and `ssincos*` families are dispatch veneers based on operand tags; the actual arithmetic bodies are elsewhere.
