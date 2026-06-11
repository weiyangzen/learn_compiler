## `sources/bpf-next/arch/m68k/fpsp040/srem_mod.S`
Implements `smod` and `srem` for 68040 FPSP extended-precision `FMOD`/`FREM`, with explicit normalization of denormal inputs, quotient-sign tracking (`SignX`, `SignY`, `SignQ`), and a shift/subtract remainder loop (`Mod_Loop`, `Rem_is_0`, `Tie_Case`). It depends on `fpsp.h` scratch-frame layout plus `t_avoid_unsupp`; integration-wise it writes the quotient low 7 bits into `FPSR` and may rescale tiny results via `Scale`, so study the bias adjustments around `Get_Mod`/`Do_Scale` and the REM tie-to-even path, which are the highest-risk correctness areas.

## `sources/bpf-next/arch/m68k/fpsp040/ssin.S`
Provides `ssin`, `scos`, `ssincos` and denormal entry points, using a fast table-based argument reduction for `|x| < 15π`, a slower multi-step reduction in `REDUCEX`, and separate sine/cosine polynomial kernels (`SINPOLY`, `COSPOLY`, `NODD`, `NEVEN`). Key data are `PITBL`, `TWOBYPI`, `SINA*`, `COSB*`, `ADJN`, and scratch slots like `RPRIME`/`SPRIME`; it integrates with `t_frcinx`, `t_extdnrm`, and `sto_cos`, and the main study risks are quadrant/sign folding via rotated integer `N`, mixed single/double/extended coefficients, and duplicated reduction logic shared with tangent.

## `sources/bpf-next/arch/m68k/fpsp040/ssinh.S`
Implements `ssinh`/`ssinhd` with three regions: ordinary `expm1`-based evaluation, a scaled large-argument path using `setox`, and direct overflow handoff to `t_ovfl`. Important constants are `T1`/`T2` for `16381*log(2)` splitting; it depends on `setoxm1`, `setox`, `t_extdnrm`, and `t_frcinx`, and the main thing to study is how sign is reintroduced via single-precision scale factors while avoiding premature overflow.

## `sources/bpf-next/arch/m68k/fpsp040/stan.S`
Implements `stan`/`stand` with the same two-tier argument reduction strategy as `ssin.S`, then evaluates `tan(r)` or `-cot(r)` through a rational approximation using `TANP*`/`TANQ*`. It depends on the local `PITBL`, `TWOBYPI`, `fpsp.h`, and `t_frcinx`/`t_extdnrm`; the risky points are the parity extraction from the reduced-argument index, the reciprocal path in `NODD`, and the duplicated `REDUCEX` machinery that must preserve remainder accuracy.

## `sources/bpf-next/arch/m68k/fpsp040/stanh.S`
Implements `stanh`/`stanhd` with small, medium, and saturating-large regimes: `expm1(2|x|)` for the core path, `exp(2|x|)` for moderate large inputs, and `sgn - sgn*eps` for huge inputs. Key configuration is `BOUNDS1`, `SGN`, `V`, and the manual exponent bump used to form `2|x|`; it integrates with `setoxm1`, `setox`, and `t_frcinx`, and the study focus should be on sign encoding via raw exponent words and the threshold split at `(5/2)log2` and `50log2`.

## `sources/bpf-next/arch/m68k/fpsp040/sto_res.S`
Contains result-routing helpers `sto_res` and `sto_cos` that copy `fp0` or `fp1` into the architectural destination selected from `CMDREG1B`, including dynamic-register-mask writes for `fp4`-`fp7`. It depends on `fpsp.h` stack/register save slots like `USER_FP0`..`USER_FP3`; integration-wise this is the final handoff after emulation, and the main risk is silent misdelivery if the bitfield extraction offsets for result destinations are wrong.

## `sources/bpf-next/arch/m68k/fpsp040/stwotox.S`
Implements `stwotox`/`stentox` plus denormal fast paths, decomposing the argument into `N = 64(M+M') + j`, fetching `2^(j/64)` from `EXPTBL`, and reconstructing via an `exp(r)` polynomial in `expr`. Important symbols are bounds tables, `L2TEN64`, `L10TWO1/2`, `LOG10`, `LOG2`, `EXPA*`, `EXPTBL`, and scratch slots `ADJFACT`, `FACT1`, `FACT2`; it integrates with `t_ovfl`, `t_unfl`, `t_frcinx`, and the main study risks are the mixed-base reduction for `10^x`, exponent rebiasing with `addw` into table entries, and the fact that final rounding is delegated to hardware behavior.

## `sources/bpf-next/arch/m68k/fpsp040/tbldo.S`
Defines `tblpre`, the opcode/stag dispatch table for FPSP unimplemented-function emulation, mapping 7-bit opcodes plus 3-bit source tag classes to concrete handlers or generic error paths. Dependencies are nearly the entire FPSP symbol surface (`ssin`, `stanh`, `pmod`, `src_nan`, `serror`, etc.); its integration role is central dispatch for `do_func`, and the main study note is that table correctness is ABI-critical because a wrong slot silently routes one instruction/tag combination to the wrong emulation or exception behavior.

## `sources/bpf-next/arch/m68k/fpsp040/util.S`
Provides shared utility logic: overflow/underflow result synthesis (`ovf_res`, `unf_sub`), opcode fetch (`get_fline`), destination-format and opclass decoders (`g_dfmtou`, `g_opcls`, `g_rndpr`), and integer register writeback via `reg_dest`. It depends on `mem_read`, `fpsp.h` frame fields like `CMDREG1B`, `CMDREG3B`, `FPCR_MODE`, and saved user registers; the dense table-driven rounding/result-selection code is the main place to study because it mediates IEEE behavior across many exception handlers.

## `sources/bpf-next/arch/m68k/fpsp040/x_bsun.S`
`fpsp_bsun` is a small branch/set-on-unordered exception wrapper that snapshots minimal state, copies `EXC_PC` into `USER_FPIAR` for 68881/68882 compatibility, restores state, and tail-branches to `real_bsun`. Its only substantial dependency is `real_bsun`; integration-wise it is a compatibility shim, and the main risk is frame-layout sensitivity around `EXC_PC` and `USER_FPIAR`.

## `sources/bpf-next/arch/m68k/fpsp040/x_fline.S`
Handles vector-11 F-line exceptions, distinguishing real illegal F-line traps, unimplemented FPSP operations, and the special case of `FMOVECR` with nonzero EA that must be converted into an unimplemented-instruction style flow. It depends on `fpsp_unimp`, `uni_2`, `mem_read`, `real_fline`, and `fpsp_fmt_error`; the tricky part is stack-frame surgery in `fix_stack`, which rewrites frame shape/version metadata before re-entering the unimplemented handler.

## `sources/bpf-next/arch/m68k/fpsp040/x_operr.S`
Implements operand-error exception handling, especially for opclass-3 integer move-outs where 68040 behavior differs from desired 68881 compatibility, including special handling for NaN payload writes and false-positive overflow cases for minimum signed byte/word/long. It depends on `mem_write`, `real_operr`, `real_inex`, `get_fline`, `reg_dest`, and saved `FPTEMP`/`ETEMP`; the highest-risk code is the pattern-matching in `check_upper`/`chklerr`/`chkwerr`/`chkberr`, because it decides whether to preserve a legitimate minimum integer or synthesize max/garbage-style results.

## `sources/bpf-next/arch/m68k/fpsp040/x_ovfl.S`
`fpsp_ovfl` saves state, forces the accumulated inexact bit the 68040 forgets, computes a compatibility overflow result through `ovf_adj`, stores it, and then routes either to `real_ovfl`, `real_inex`, or normal completion. It depends on `ovf_r_x2`, `ovf_r_x3`, `store`, `g_opcls`, `b1238_fix`, and saved E1/E3 frame metadata; study the E3 dirty-bit clearing and the separation between opclass-3 memory stores versus other destinations, since that controls both architectural state and follow-on exception delivery.

## `sources/bpf-next/arch/m68k/fpsp040/x_snan.S`
Handles signaling-NaN exceptions for both move-out and non-move-out cases, converting SNAN payloads into quiet NaN outputs for integer destinations when traps are masked and building busy frames when traps are enabled. It depends on `get_fline`, `mem_write`, `real_snan`, `real_inex`, `reg_dest`, and tag fields like `DTAG`/`ETEMP`; the main risk is the split between destination/source NaN priority and the byte/word/long writeback logic that manually slices mantissa bits.

## `sources/bpf-next/arch/m68k/fpsp040/x_store.S`
Shared store backend for exception handlers, routing internal extended results either to FPU registers or to memory in extended/single/double external formats. It depends on `mem_write`, `get_fline`, `g_opcls`, `g_dfmtou`, and `reg_dest`; the critical study area is the ad hoc precision conversion in `dest_sgl`/`dest_dbl`, which repacks sign/exponent/mantissa without an explicit rounding pass and therefore assumes prior exception-path rounding work.

## `sources/bpf-next/arch/m68k/fpsp040/x_unfl.S`
Implements underflow handling: pick rounding precision (`g_rndpr`), denormalize via `denorm`, round via `round`, store via `store`, and then deliver `real_unfl`, `real_inex`, or normal completion. It depends on `denorm`, `round`, `g_opcls`, `g_dfmtou`, `b1238_fix`, and the E1/E3 temporary operand slots; the subtle part is the precision override for `fsgldiv`/`fsglmul` and the post-round exponent decrement for opclass-3 single/double denormals.

## `sources/bpf-next/arch/m68k/fpsp040/x_unimp.S`
Primary unimplemented-instruction entry: validate the short `fsave` frame, clear user FP status/control state, fetch operands with `get_op`, execute with `do_func`, optionally store with `sto_res`, and then finish through `gen_except`. It depends on `fpsp_fmt_error` and almost the whole FPSP execution pipeline; integration-wise this is the main emulation entry point, and the notable study detail is that it deliberately zeroes live FPCR/FPSR state before software execution to emulate hardware-side exception collection.

## `sources/bpf-next/arch/m68k/fpsp040/x_unsupp.S`
Handles unsupported data-type exceptions (packed, denormal, unnormalized) by fetching operands, normalizing/unpacking with `get_op`, restoring the operation with `res_func`, and then returning through `gen_except` so the 68040 can complete execution. It depends on `fpsp_fmt_error`, `get_op`, and `res_func`; the main risk is that it preserves condition-code bits differently for `fmove out`, so consumers need to understand that this path is partly “repair and retry” rather than full emulation.

## `sources/bpf-next/arch/m68k/hp300/Makefile`
Minimal build manifest for the HP300 machine directory, compiling `config.o`, `time.o`, and `reboot.o` into `obj-y`. Its integration role is purely Kbuild selection; if one of those translation units is stubbed or incomplete, this Makefile still pulls it into the architecture build.

## `sources/bpf-next/arch/m68k/hp300/config.c`
HP300 platform setup code: parses bootinfo records (`hp300_parse_bootinfo`), exposes `hp300_ledstate`, provides RTC access helpers, binds machine callbacks in `config_hp300`, and identifies the model string from `hp300_models`. Dependencies include machine globals in `machdep`, HP300 boot tags, low-level I/O macros, and `hp300_sched_init`; main risks are the busy-wait RTC protocol and the hard `panic("Unknown HP9000 Model")`, while study should focus on how bootinfo tags and machine callback registration compose the board bring-up path.

## `sources/bpf-next/arch/m68k/hp300/hp300map.map`
Defines the HP300 keyboard map, including base/shift/control/alt bindings, console-switch chords, escape-sequence strings for function/navigation keys, and compose-key tables. It integrates with Linux keymap tooling rather than compiled C/ASM code; the visible risk is encoding quality in the compose table, where many accented outputs appear as replacement characters in this prompt and could indicate source-encoding sensitivity.

## `sources/bpf-next/arch/m68k/hp300/reboot.S`
Exports `hp300_reset` but currently implements it as `jmp hp300_reset`, i.e. an intentional infinite loop. Integration-wise `config_hp300` installs this as `mach_reset`; the source comment explicitly says reboot “doesn't work yet,” so the operational risk is obvious: any caller hangs instead of resetting hardware.

## `sources/bpf-next/arch/m68k/hp300/time.c`
Implements HP300 timer and clocksource support: interrupt handler `hp300_tick`, free-running clock readback `hp300_read_clk`, and hardware initialization in `hp300_sched_init`. Dependencies are low-level timer registers at `CLOCKBASE`, `request_irq`, `legacy_timer_tick`, `timer_heartbeat`, and `clocksource_register_hz`; study should focus on the latched-counter read sequence and `clk_offset` handling around pending interrupts, since that preserves monotonicity across rollover windows.

## `sources/bpf-next/arch/m68k/hp300/time.h`
Single-purpose header declaring `hp300_sched_init()`. Its role is just to connect `config.c` and `time.c`; no risks beyond keeping the declaration consistent with the implementation.

## `sources/bpf-next/arch/m68k/ifpsp060/Makefile`
Kbuild manifest for the 68060 integer/floating-point support package, building `fskeleton.o`, `iskeleton.o`, and `os.o`. Integration role is straightforward, but it means the embedded Motorola package sources are first-class architecture objects rather than optional samples.

## `sources/bpf-next/arch/m68k/ifpsp060/fskeleton.S`
Motorola 68060 FPSP integration skeleton: defines OS call-out stubs (`_060_real_*`, `_060_fpsp_done`), public package entry veneers (`_060_fpsp_*`), a fixed-size 128-byte call-out table `_FP_CALL_TOP`, and finally includes the real package body via `#include "fpsp.sa"`. Dependencies are the surrounding OS handlers (`trap`, `_060_isp_done`, memory access helpers), and the main study note is that this file is both ABI glue and build container for the large external package, so the relative offsets in `_FP_CALL_TOP` are critical.

## `sources/bpf-next/arch/m68k/ifpsp060/iskeleton.S`
Equivalent integration skeleton for the 68060 integer support package: provides `_060_isp_done`, exception exits like `_060_real_chk`/`_060_real_divbyzero`, CAS/CAS2 hooks, page lock/unlock helpers, entry veneers, and the `_I_CALL_TOP` call-out table before including `isp.sa`. It depends on Linux exception-return machinery (`SAVE_ALL_INT`, `ret_from_exception`) plus 060-specific access helpers; the notable risk is in `_060_real_lock_page`, which uses `plpaw` and exception tables to pre-touch user pages and therefore bridges deeply between Motorola sample code and Linux VM semantics.

## `sources/bpf-next/arch/m68k/ifpsp060/os.S`
Supplies shared 68060 ISP/FPSP OS call-outs for data/instruction memory reads and writes in supervisor vs user space, plus trace and access-error exits. Dependencies are `trap`, `buserr`, `movs.*` user-space accesses, and fixup/exception-table entries for fault recovery; the main study area is how the byte/word/long helpers return success/failure in `d1`, because the emulation packages rely on these as their memory abstraction boundary.
