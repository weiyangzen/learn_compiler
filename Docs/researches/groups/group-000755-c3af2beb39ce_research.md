## `sources/bpf-next/arch/m68k/fpsp040/do_func.S`
- Purpose: central dispatcher for unimplemented FP operations on 68040 FPSP. It decodes `CMDREG1B`/`STAG`, special-cases `fmovecr`, and jumps into emulation or forced-result helpers.
- Important symbols: `do_func`, `serror`, forced constants (`PONE`, `PZERO`, `PINF`, `QNAN`, `PPIBY2`), helper loaders `ld_*`, special wrappers `sslogn*`, `sslog2*`, `sslog10*`, `sslognp1`, and dyadic dispatchers `pmod`, `prem`, `pscale`.
- Dependencies: relies heavily on `fpsp.h` frame layout and external handlers such as `t_dz2`, `t_operr`, `t_inx2`, `t_resdnrm`, `src_nan`, `dst_nan`, `sto_cos`, plus algorithm bodies like `slogn`, `smod`, `srem`, `sscale`, `smovcr`.
- Integration role: this is the boundary between trap-time operand classification and actual math kernels. It also normalizes architected behavior for zero/inf/NaN cases before calling slower algorithm code.
- Risks: dense tag/opcode table logic and manual FPSR/FPCR manipulation are easy to break; quotient-byte handling for `fmod`/`frem` depends on sign-bit conventions in temporary frame slots; illegal-extension detection is narrow and table-index math must stay aligned with `tblpre`.
- Study notes: read this with `tbldo/tblpre` semantics in mind; the `pmod`/`prem`/`pscale` mini-dispatch tables show the operand-class matrix the package implements.

## `sources/bpf-next/arch/m68k/fpsp040/fpsp.h`
- Purpose: authoritative ABI/layout header for the FPSP stack frame, saved FPU state, local scratch area, tags, FPSR/FPCR bits, frame sizes, and vector constants.
- Important symbols: local offsets (`USER_FPCR`, `USER_FPSR`, `ETEMP`, `FPTEMP`, `WBTEMP`, `CMDREG1B`, `STAG`, `DTAG`), bit names (`sign_bit`, `snan_bit`, `inex2_bit`, `q_sn_bit`), masks (`dzinf_mask`, `ovfinx_mask`, `snaniop_mask`), and frame constants (`BUSY_SIZE`, `UNIMP_40_SIZE`, `IDLE_SIZE`).
- Dependencies: every assembly file here includes this header; all negative/positive offset addressing assumes the exact `link a6,#-LOCAL_SIZE` prologue documented in comments.
- Integration role: this is the contract that lets separate exception, rounding, and transcendental modules share the same saved frame and exception-state representation.
- Risks: any offset or bit-definition mismatch would silently corrupt trap handling; many routines assume aliasing like `LOCAL_EX=0` for scratch floats and that tag bits live in the high bits of one byte.
- Study notes: the comments explain the expected exception-entry prologue/epilogue and are necessary to understand why many routines access “user” registers through memory instead of live registers.

## `sources/bpf-next/arch/m68k/fpsp040/gen_except.S`
- Purpose: converts FPSP-computed status in `USER_FPSR` plus enable bits in `USER_FPCR` into a restorable hardware exception frame, choosing whether to report E1/E3/busy/unimp exceptions or suppress them.
- Important symbols: `gen_except`, `exc_tbl`, `commonE1`, `commonE3`, `ovfl_unfl`, `do_clean`, `finish_up`, `bug1384`.
- Dependencies: uses `fpsp.h` frame sizes/offsets, external exit points `real_trace`, `fpsp_done`, `fpsp_fmt_error`, and assumes emulation routines have already populated `FP_SCR1`, `RES_FLG`, `UFLG_TMP`, `CU_ONLY`, and `USER_FPSR`.
- Integration role: final bridge from software emulation back to architected 68040 exception delivery. It grows/shrinks fsave frames, synthesizes `CMDREG3B`, and preserves visible exception ordering.
- Risks: frame-format branching is brittle and hardware-version dependent; busy/unimp conversion and the `bug1384` workaround are subtle, and incorrect `E1/E3/UFLAG` transitions could report the wrong exception on return.
- Study notes: exception priority is encoded via `bfffo` over the enabled-exception byte; this file is the best place to understand how software status becomes a real trap.

## `sources/bpf-next/arch/m68k/fpsp040/get_op.S`
- Purpose: preprocesses operands for unsupported/unimplemented instructions by classifying opclass, unpacking packed decimals, normalizing unnormals, and retagging denormals/normals before either software completion or hardware retry.
- Important symbols: `get_op`, `uns_getop`, `uni_getop`, `chk_dy_mo`, `mk_norm`, `unpack`, plus large constant tables for `fmovecr`/decimal support (`PIRN`, `SMAL*`, `BIG*`, `PTEN*`).
- Dependencies: external helpers `nrm_zero`, `decbin`, `round`; uses `fpsp.h` tags and command-word bits heavily.
- Integration role: sits early in the trap pipeline. It decides whether later stages should see normalized operands, packed-decimal conversions, or unchanged denormals, and updates `CMDREG1B`, `STAG`, `DTAG`, and `DY_MO_FLG` accordingly.
- Risks: opclass detection is bit-level and split across unsupported vs unimplemented paths; packed-decimal special-case handling mutates command words to prevent retraps; `mk_norm` behavior differs by trap source and opclass.
- Study notes: `mk_norm` is key: it normalizes mantissas, decides norm vs denorm, and may set underflow status for unsupported data-type flows.

## `sources/bpf-next/arch/m68k/fpsp040/kernel_ex.S`
- Purpose: shared exception-result helpers used by math kernels to force architected divide-by-zero, operand error, underflow, overflow, inexact, NaN, and denormal-result behavior.
- Important symbols: `t_dz`, `t_dz2`, `t_operr`, `t_unfl`, `t_ovfl`, `t_ovfl2`, `t_inx2`, `t_frcinx`, `dst_nan`, `src_nan`, `t_extdnrm`, `t_resdnrm`, `t_avoid_unsupp`.
- Dependencies: external helpers `ovf_r_k`, `unf_sub`, `nrm_set`; depends on callers setting `a0` to the exceptional operand and on `d1` often holding the saved user FPCR for NaN return paths.
- Integration role: algorithm files call into these routines instead of open-coding FPSR/FPCR semantics. They centralize store suppression, exceptional operand formation, and underflow/overflow writeback preparation.
- Risks: several helpers rely on implicit caller state (`a0`, `d1`, frame scratch contents); NaN handling mutates source/destination payloads differently depending on trap enables; underflow code must mirror hardware-visible WBTEMP/STICKY behavior.
- Study notes: compare `t_extdnrm` vs `t_resdnrm` for “f(x)=x” denormal flows; they differ mainly in whether inexact/accrued bits are forced.

## `sources/bpf-next/arch/m68k/fpsp040/res_func.S`
- Purpose: completion path for unsupported-data traps. It normalizes denormal operands, decides whether the 68040 can retry the instruction, handles CU-only cases in software, and performs move-out/packed conversions.
- Important symbols: `res_func`, `cu_norm`, `cu_dnrm`, `ck_wrap`, `frcfpn`, `wr_etemp`, `mv_out`, integer converters `li/wi/bi`, floating move-out paths `xp/sgp/dp`, packed-output path `pack_out`/`p_move`.
- Dependencies: external helpers `mem_write`, `bindec`, `get_fline`, `round`, `denorm`, `dest_ext/dest_dbl/dest_sgl`, `unf_sub`, `nrm_set`, `dnrm_lp`, `ovf_res`, `reg_dest`, `t_ovfl`, `t_unfl`.
- Integration role: this is the “retry or finish in software” engine for unsupported operands. It can either rewrite the frame so the FPU re-executes with normalized data or fully compute/store results.
- Risks: extremely branchy control flow with many instruction-specific fast paths; `DNRM_FLG`/`DY_MO_FLG` encode state compactly and drive wraparound logic for dyadic ops; move-out integer bounds are hand-coded and precision-sensitive.
- Study notes: the `ck_wrap` block is the most architecture-specific part, handling exponent-wrap cases where hardware retry is impossible or wrong.

## `sources/bpf-next/arch/m68k/fpsp040/round.S`
- Purpose: rounding, normalization, and denormalization core used across the FPSP.
- Important symbols: `round`, `ext_grs`, per-mode handlers `rnd_near/rnd_zero/rnd_mnus/rnd_plus`, per-precision incrementors `add_ext/add_sgl/add_dbl`, plus normalization helpers `nrm_zero`, `nrm_set`, `denorm`, `dnrm_lp`.
- Dependencies: uses `fpsp.h` scratch layout and updates `USER_FPSR` inexact bits directly; called by many modules (`smovecr`, `sint`, `res_func`, `kernel_ex`, `setox` paths).
- Integration role: numerical primitive layer for precision control. Everything that needs IEEE-style round-to-nearest/zero/plus/minus for ext/sgl/dbl funnels through here.
- Risks: `d0` and `d1` carry overloaded calling conventions (`g/r/s`, precision, mode); `dnrm_lp` treats E3/WBTEMP cases specially; off-by-one errors here would corrupt virtually every emulated result.
- Study notes: `ext_grs` explains how the package derives guard/round/sticky from extended results before truncation. `nrm_zero` vs `nrm_set` is the main “denorm-aware vs force-normalize” distinction.

## `sources/bpf-next/arch/m68k/fpsp040/sacos.S`
- Purpose: software implementation of `facos`, with a separate denormal entry.
- Important symbols: `sacos`, `sacosd`, constants `PI`, `PIBY2`, branch labels `ACOSBIG`, `ACOSP1`.
- Dependencies: external `satan`, `t_operr`, `t_frcinx`; assumes user FPCR is saved in `d1` and may temporarily overwrite input memory at `a0`.
- Integration role: one transcendental kernel dispatched from `do_func`; it computes normal-range results via `2*atan(sqrt((1-x)/(1+x)))` and delegates exception/inexact reporting to shared helpers.
- Risks: clobbers the caller-provided operand slot to pass reduced arguments to `satan`; exact `|x|=1` cases intentionally trigger/avoid inexact in different ways, so FPCR restoration order matters.
- Study notes: denormal input is approximated as `pi/2` plus forced inexact, matching the documented small-argument behavior.

## `sources/bpf-next/arch/m68k/fpsp040/sasin.S`
- Purpose: software implementation of `fasin`, with denormal special entry.
- Important symbols: `sasin`, `sasind`, constant `PIBY2`, path labels `asinbig`.
- Dependencies: external `satan`, `t_operr`, `t_frcinx`, `t_extdnrm`; uses `d1` as saved FPCR and uses stack to preserve `fp2`.
- Integration role: transcendental kernel for `asin`, using `atan(x / sqrt((1-x)(1+x)))` in the normal range and shared exception helpers elsewhere.
- Risks: exact `|x|=1` case multiplies `pi/2` by a synthesized sign-only single-precision value on stack; denormal path defers to `t_extdnrm`, so behavior depends on shared denorm-exception policy.
- Study notes: unlike `acos`, denormals are treated as “return x” through `t_extdnrm`, reflecting odd-function behavior.

## `sources/bpf-next/arch/m68k/fpsp040/satan.S`
- Purpose: software implementation of `fatan`, including denormal and huge/small argument specializations.
- Important symbols: `satan`, `satand`, bound constants, coefficient tables `ATANA*`, `ATANB*`, `ATANC*`, large lookup table `ATANTBL`, scratch aliases `X`, `ATANF`.
- Dependencies: external `t_frcinx`, `t_extdnrm`; uses `fpsp.h` scratch slots as local storage and assumes `d1` carries saved FPCR.
- Integration role: reused directly by `sacos`/`sasin` and as a standalone operation. It combines table-driven argument reduction for medium inputs with dedicated polynomial regimes for tiny and huge inputs.
- Risks: heavy dependence on precomputed table layout and compact exponent/fraction indexing; some code paths overwrite `FP_SCR1/2`, so callers must honor the standard scratch contract.
- Study notes: the three regimes are clear: table method for `1/16 <= |x| < 16`, odd polynomial for small `x`, reciprocal-plus-`pi/2` reduction for large `x`.

## `sources/bpf-next/arch/m68k/fpsp040/satanh.S`
- Purpose: software implementation of `fatanh`, plus denormal entry.
- Important symbols: `satanh`, `satanhd`, label `ATANHBIG`.
- Dependencies: external `slognp1`, `t_dz`, `t_operr`, `t_frcinx`, `t_extdnrm`; uses stack to preserve saved FPCR and a synthesized signed `1/2`.
- Integration role: transcendental kernel using `sign(x) * 0.5 * log1p(2|x|/(1-|x|))` on `|x|<1`, divide-by-zero handling on `|x|=1`, and operand error otherwise.
- Risks: exact-boundary behavior depends on `t_dz` vs `t_operr`; reduced argument is written back through `a0` for `slognp1`.
- Study notes: this file is a small, readable example of how transcendental kernels compose through other FPSP kernels instead of duplicating polynomial logic.

## `sources/bpf-next/arch/m68k/fpsp040/scale.S`
- Purpose: emulates `fscale`, scaling destination exponent by integer-truncated source.
- Important symbols: `sscale`, `SRC_BNDS`, path labels `src_small`, `src_in`, `src_neg`, `fix_dnrm`, `fix_unfl`, `dst_dnrm`, `src_out`.
- Dependencies: external `t_ovfl2`, `t_unfl`, `round`, `t_resdnrm`; depends on `FPTEMP` as destination and `ETEMP` as source.
- Integration role: selected from `do_func`/`pscale` when operand tags admit actual scaling. It handles fast exponent edits for common cases and falls back to shared underflow/overflow helpers for denormal or extreme results.
- Risks: integer conversion of the source uses forced round-to-zero in live FP state; denormal-fix loops manually shift mantissas and set FPSR bits, which is easy to get subtly wrong.
- Study notes: `fscale` is mostly exponent arithmetic, so this file is a good contrast with polynomial transcendental kernels.

## `sources/bpf-next/arch/m68k/fpsp040/scosh.S`
- Purpose: software implementation of `fcosh`.
- Important symbols: `scosh`, `scoshd`, constants `T1`, `T2`, `TWO16380`, labels `COSHBIG`, `COSHHUGE`.
- Dependencies: external `setox`, `t_ovfl`, `t_frcinx`; uses saved FPCR in `d1`.
- Integration role: transcendental kernel with three regimes: normal `0.5*(exp(|x|)+exp(-|x|))`, near-overflow scaled-exp reconstruction, and definite-overflow forcing.
- Risks: large-argument path modifies source sign in memory before tail-calling `t_ovfl`; exact cutoff constants are magic and correctness depends on them matching the commentary.
- Study notes: the split around `16380 log2` vs `16480 log2` is specifically to avoid premature overflow while still returning a mathematically correct huge `cosh`.

## `sources/bpf-next/arch/m68k/fpsp040/setox.S`
- Purpose: main `exp`/`expm1` implementation suite, including denormal variants `setoxd` and `setoxm1d`.
- Important symbols: `setox`, `setoxd`, `setoxm1`, `setoxm1d`, tables `EXPTBL`, constants `L2`, `EXPA*`, `EM1A*`, `EM1B*`, `HUGE`, `TINY`, scratch aliases `ADJFLAG`, `SCALE`, `ADJSCALE`, `SC`, `ONEBYSC`.
- Dependencies: external `t_frcinx`, `t_extdnrm`, `t_unfl`, `t_ovfl`; relies on `fpsp.h` scratch slots and saved FPCR in `d1`.
- Integration role: core transcendental engine reused directly (`scosh`) and indirectly from other functions. It performs table-based range reduction by multiples of `log2/64`, polynomial approximation, then scale reconstruction.
- Risks: large amount of numerical state is packed into scratch frame fields and live FP regs; the “adjusted scale” overflow-avoidance path for huge exponents is subtle; some extreme paths intentionally tail-call shared overflow/underflow helpers instead of finishing locally.
- Study notes: comments are unusually detailed and worth trusting; this is one of the central numerical kernels in the subset.

## `sources/bpf-next/arch/m68k/fpsp040/sgetem.S`
- Purpose: implements `fgetexp`/`fgetman` and denormal variants.
- Important symbols: `sgetexp`, `sgetexpd`, `sgetman`, `sgetmand`, local helper `shft`.
- Dependencies: external `nrm_set`; uses `a0` as operand pointer and `USER_FPCR` to clear precision/mode when extracting mantissas.
- Integration role: simple utility kernels reached from `do_func`; they expose exponent/mantissa decomposition without full transcendental machinery.
- Risks: `sgetexpd` and `sgetmand` mutate the input operand in-place while normalizing/shifting; callers must supply scratchable operand storage.
- Study notes: `sgetman` forces exponent to `+/-0x3fff`, while denormal mantissa extraction first left-shifts until the integer bit becomes visible.

## `sources/bpf-next/arch/m68k/fpsp040/sint.S`
- Purpose: implements `fint`, `fintrz`, internal helper `sintdo`, and denormal entry `sintd`.
- Important symbols: `sint`, `sintrz`, `sintdo`, `sintd`, shared worker `sintexc`.
- Dependencies: external `dnrm_lp`, `nrm_set`, `round`, `t_inx2`, `ld_pone`, `ld_mone`, `ld_pzero`, `ld_mzero`, `snzrinx`.
- Integration role: integer-rounding kernel used both for emulated instructions and by decimal-conversion support (`bindec` path via `sintdo`).
- Risks: result mode is encoded into `L_SCR1`; range checks rely on unbiased-exponent thresholds `0x403e` and `0x3ffd`; denormal cases are fully special-cased and must match IEEE directed-rounding semantics exactly.
- Study notes: the main algorithm is “unnormalize to 2^63 scale, round, then renormalize,” which explains the call sequence `dnrm_lp -> round -> nrm_set`.

## `sources/bpf-next/arch/m68k/fpsp040/skeleton.S`
- Purpose: Linux/m68k integration layer for FPSP trap entry/exit, real exception fallbacks, user-memory access, and final return to the kernel’s generic exception path.
- Important symbols: trap entry stubs `ovfl`, `unfl`, `snan`, `operr`, `bsun`, `fline`, `unsupp`; real handlers `real_*`; `fpsp_done`, `fpsp_fmt_error`, `mem_write`, `mem_read`, `copyout`, `copyin`.
- Dependencies: Linux headers `<linux/linkage.h>`, `<asm/entry.h>`, `<asm/asm-offsets.h>`, kernel macros like `SAVE_ALL_INT`, `GET_CURRENT`, `ret_from_exception`, external FPSP frontends `fpsp_*`, and kernel handlers like `trap_c`.
- Integration role: this is the system-dependent glue the Motorola package expects downstream users to customize. In Linux it converts between FPSP-managed FPU state and the kernel trap model.
- Risks: mixes FPSP frame surgery with kernel exception machinery; bug-specific paths (`b1238_fix`, bug 1232 handling) are mask/version sensitive; supervisor/user copy helpers depend on `moves` fault fixups and exception tables.
- Study notes: unlike most files, this one is OS glue rather than math; comments explicitly distinguish “real” hardware exceptions from ones FPSP can fully absorb.

## `sources/bpf-next/arch/m68k/fpsp040/slog2.S`
- Purpose: thin wrappers for `log10` and `log2`, normalized and denormalized.
- Important symbols: `slog10`, `slog10d`, `slog2`, `slog2d`, constants `INV_L10`, `INV_L2`, `invalid`, `continue`.
- Dependencies: external `slogn`, `slognd`, `t_frcinx`, `t_operr`; uses `d1` as saved FPCR.
- Integration role: composition layer on top of natural-log kernels. `slog2` also short-circuits exact powers of two by inspecting exponent/mantissa fields directly.
- Risks: power-of-two fast path depends on exact extended-format layout in memory; negative-input rejection happens before calling `slogn`, so behavior must stay aligned with wrapper assumptions.
- Study notes: this file is intentionally small; most real work is delegated to `slogn`/`slognd`.

## `sources/bpf-next/arch/m68k/fpsp040/slogn.S`
- Purpose: main natural-log and `log1p` implementation, including denormal handling.
- Important symbols: `slogn`, `slognd`, `slognp1`, `slognp1d`, coefficient tables `LOGA*`, `LOGB*`, large `LOGTBL`, bounds `BOUNDS1/2`, scratch aliases `ADJK`, `X`, `F`, `KLOG2`, `SAVEU`.
- Dependencies: external `t_frcinx`, `t_extdnrm`, `t_operr`, `t_dz`; uses `fpsp.h` scratch frame heavily and saved FPCR in `d1`.
- Integration role: core log engine used directly and by `slog2`, `slog10`, `satanh`. It supports near-1 polynomial expansions, table-driven general reduction, and careful `log1p` handling to preserve small-argument accuracy.
- Risks: denormal normalization manually reconstructs a normalized surrogate and tracks exponent adjustment in `ADJK`; `log1p` has multiple careful branches to avoid cancellation, and those branches depend on compact-format comparisons.
- Study notes: this is another central numerical kernel. The distinction between “near 1” odd-polynomial path and general table-driven `log(F)+log(1+u)` path is the key structural idea.

## `sources/bpf-next/arch/m68k/fpsp040/smovecr.S`
- Purpose: emulates `fmovecr`, returning architected constants rounded to user precision/mode.
- Important symbols: `smovcr`, mode/precision constant tables imported from `get_op.S` (`PIRN`, `SMAL*`, `BIG*`), local `FZERO`, paths `PI_TBL`, `SM_TBL`, `BG_TBL`, `set_finx`.
- Dependencies: external `round` and the exported constant tables; uses `USER_FPCR`, `USER_FPSR`, and scratch `FP_SCR1`.
- Integration role: special entry from `do_func` because `fmovecr` does not use the normal unimplemented-opcode format. It translates the immediate offset into a constant, sets inexact when required, then optionally rounds to single/double.
- Risks: offset decoding is sparse and many ranges intentionally map to zero; correctness depends on the table contents in `get_op.S` matching rounding-mode expectations.
- Study notes: unlike most files, this is mostly lookup-plus-rounding logic; it is a compact example of how FPSP separates architectural constant selection from shared rounding machinery.
