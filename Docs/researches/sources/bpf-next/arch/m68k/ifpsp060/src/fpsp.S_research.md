# Research: sources/bpf-next/arch/m68k/ifpsp060/src/fpsp.S

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/arch/m68k/ifpsp060/src/fpsp.S`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/arch/m68k/ifpsp060/src/fpsp.S/chunk-5660ed393eb4-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/arch/m68k/ifpsp060/src/fpsp.S/chunk-5660ed393eb4-00002-of-00003_research.md` |
| 3 | 524288-761577 | `Docs/researches/chunks/sources/bpf-next/arch/m68k/ifpsp060/src/fpsp.S/chunk-5660ed393eb4-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-5660ed393eb4-00001-of-00003`

## `sources/bpf-next/arch/m68k/ifpsp060/src/fpsp.S`

Partial-view notes for the visible chunk of the M68060 FPSP assembly package.

**Purpose**
- This file is the core Motorola 68060 Floating Point Software Package entry layer plus a large part of the emulation/runtime body.
- It handles 68060 FPU exception entry, stack-frame repair, operand normalization/skew correction, software emulation of unsupported FP operations, and handoff back to OS-specific handlers.
- The visible portion also includes transcendental/math kernels (`sin/cos/tan/atan/asin/acos/exp/expm1/cosh/sinh`) and the dispatch table used by unimplemented-instruction emulation.

**Important symbols and configuration**
- `_060FPSP_TABLE` is the exported branch table/ABI surface for linkers or callers. Early entries branch to `_fpsp_snan`, `_fpsp_operr`, `_fpsp_ovfl`, `_fpsp_unfl`, `_fpsp_dz`, `_fpsp_inex`, `_fpsp_fline`, `_fpsp_unsupp`, `_fpsp_effadd`.
- Offset constants like `_off_ovfl`, `_off_done`, `_off_imr`, `_off_dmw` define a PC-relative jump/callout table layout. Stub routines (`_fpsp_done`, `_real_ovfl`, `_imem_read`, `_dmem_write_long`, etc.) indirect through this table and end with `rtd &0x4`, so stack/call discipline is part of the ABI.
- Large `set` blocks define exception-frame layout (`EXC_SR`, `EXC_PC`, `EXC_VOFF`, `EXC_EA`), saved-register layout, FP scratch slots, operand tags (`NORM`, `ZERO`, `INF`, `QNAN`, `DENORM`, `SNAN`, `UNNORM`), FPCR/FPSR bits, vector offsets, and special condition flags. These constants are foundational to every handler.
- Math constants and polynomial tables are embedded directly in assembly: `PI`, `PIBY2`, `TWOBYPI`, `PITBL`, `ATANTBL`, `EEXPTBL`, and many coefficient blocks (`SINA*`, `COSB*`, `TAN*`, `ATAN*`, `EM1*`, etc.).

**Visible control-flow / integration role**
- Exception handlers visible here:
  - `_fpsp_ovfl`, `_fpsp_unfl`: emulate overflow/underflow cases, decide between silent completion, reinserting enabled exception state, rerouting to inexact, or trace handoff.
  - `_fpsp_unsupp`: handles unimplemented data types, including packed format and move-out cases; performs operand extraction, emulation dispatch, exception prioritization, and stack-frame surgery for special `a7` modes.
  - `_fpsp_effadd`: handles unimplemented effective-address cases, including immediate extended/packed operands, `fmovm`, FPU-disabled precedence, and access-error synthesis.
  - `_fpsp_operr`, `_fpsp_snan`, `_fpsp_inex`, `_fpsp_dz`: repair source operands and/or emulate move-out default results before tail-calling OS handlers.
  - `_fpsp_fline`: distinguishes true F-line illegal instructions from FPU-disabled and “actually unimplemented FP” cases.
  - `_fpsp_unimp`: emulates unsupported FP instructions plus `ftrapcc`/`fdbcc`/`fscc`, handles enabled exception reinsertion, trace conversion, BSUN/trap conversion, and result storage.
- Shared helper logic visible in this chunk:
  - `fix_skewed_ops`: repairs hardware-supplied single/double operands that arrive in skewed extended format.
  - `funimp_skew`: intentionally re-skews operands before reinserting an exception frame when hardware expects the odd internal encoding.
  - `_mem_write2`: routes memory writes differently for supervisor-mode cases.
- Emulation dispatch:
  - `tbl_unsupp` is referenced repeatedly for opclass 0/2/3 software emulation but is not visible in this chunk.
  - `tbl_trans` is visible and maps unimplemented opcodes + source tags to specific math kernels or exception-producing helpers.
- The math kernels operate in terms of stack scratch slots and FPU registers, and they rely on shared trailer labels like `t_inx2`, `t_pinx2`, `t_catch`, `t_operr`, `t_ovfl2`, `t_unfl2`, `t_extdnrm`, which are referenced here but not shown.

**Dependencies visible from calls/comments**
- Callouts / external integration points used heavily: `_imem_read_long`, `_imem_read_word`, `_imem_read`, `_dmem_write_*`, `_dmem_read_*`, `_real_*` OS hooks, `_fpsp_done`.
- Other internal-but-not-visible helpers: `set_tag_x`, `unnorm_fix`, `load_fpn1`, `load_fpn2`, `store_fpreg`, `fout`, `get_packed`, `decbin`, `_load_fop`, `smovcr`, `_ftrapcc`, `_fdbcc`, `_fscc`, `fmovm_dynamic`, `fmovm_ctrl`, `fmovm_calc_ea`, `_calc_ea_fout`, `norm`, `dnrm_lp`, `sto_cos`.
- The file assumes exact 68060/68k architectural semantics: `fsave/frestore`, `fmovm`, `movc %pcr`, `usp`, `rte`-compatible stack layouts, vector offsets, and PC-relative dispatch.

**Risks / maintenance hazards**
- Highly coupled ABI: stack offsets, frame formats (`0x2024`, `0x402c`, etc.), and FPSP table offsets must stay exact; small edits can silently break exception recovery.
- Many paths depend on undocumented/quirky 68060 behavior explicitly called out in comments, including bogus underflow cases and skewed operand encodings.
- Supervisor/user-mode and `-(a7)` / `(a7)+` special cases perform manual stack-frame relocation; these are fragile and hard to validate without architecture-specific tests.
- Exception precedence is encoded procedurally across many handlers; changes risk breaking SNAN/OPERR/OVFL/UNFL/DZ/INEX ordering.
- The visible file mixes low-level exception plumbing with high-level transcendental kernels, so local changes can affect both correctness and trap behavior.
- This chunk is truncated mid-`ssinh` path, so any conclusions about later helpers, tables, or final control-flow are incomplete.

**Study notes**
- Read this file in layers:
  1. FPSP table and stub callouts.
  2. Frame-layout constants and FPSR/FPCR bit definitions.
  3. Per-exception entry handlers.
  4. Shared operand-repair helpers (`fix_skewed_ops`, `funimp_skew`).
  5. `tbl_trans` opcode/tag dispatch.
  6. Individual transcendental kernels and their coefficient tables.
- For understanding behavior, track three recurring state objects: exception stack frame, saved FPU state frame (`FP_SRC`/`FP_DST` scratch), and user FP control/status registers.
- The comments are unusually strong and often define intended semantics more explicitly than the code structure; they are essential for reconstructing why handlers branch to `_real_*` versus `_fpsp_done`.
- The visible math kernels use classic argument reduction plus polynomial/rational approximations, with explicit attention to monotonicity, ulp bounds, and exception generation under user rounding mode.

### Chunk 2: `chunk-5660ed393eb4-00002-of-00003`

## `sources/bpf-next/arch/m68k/ifpsp060/src/fpsp.S` (chunk 2/3)

This chunk is the core of the Motorola 68060 FPSP transcendental/emulation layer. It implements high-level math entry points (`stanh`, `slogn`, `slognp1`, `satanh`, `slog10`, `slog2`, `stwotox`, `stentox`, `smovcr`, `sscale`, `smod`, `srem`) plus a large amount of shared exception handling, operand classification, dispatch, and software emulation for unsupported FPU operations (`fmul`, `fdiv`, `fin`, `fneg`, `fabs`, `fadd`, `fsub`, `fsqrt`, `fcmp`, `ftst`, `fint`, `fintrz`, `_fdbcc`).

**Important symbols and tables**
- Math/transcendental front doors:
  - `stanh`/`stanhd`: tanh for normal/denormal inputs.
  - `slogn`, `slognd`, `slognp1`, `slognp1d`: `log(x)` and `log(1+x)`.
  - `satanh`, `satanhd`: inverse hyperbolic tangent.
  - `slog10`, `slog10d`, `slog2`, `slog2d`: base-10/base-2 logs layered on `slogn`/`slognd`.
  - `stwotox`, `stwotoxd`, `stentox`, `stentoxd`: `2^x` and `10^x`.
  - `smovcr`: ROM constant loader with rounding-sensitive tables.
  - `sscale`, `smod`, `srem`: emulation of `FSCALE`, `FMOD`, `FREM`.
- Polynomial/table data:
  - `LOGOF2`, `LOGA1..LOGA6`, `LOGB1..LOGB5`, `LOGTBL`, `LTHOLD`: log/log1p approximations and lookup table data.
  - `INV_L10`, `INV_L2`: conversion from natural log to log10/log2.
  - `L2TEN64`, `L10TWO1`, `L10TWO2`, `LOG10`, `LOG2`, `EXPA1..EXPA5`, `TEXPTBL`: exp/reconstruction constants for `2^x` and `10^x`.
  - `PIRN`, `PIRZRM`, `PIRP`, `SMAL*`, `BIG*`: `FMOVCR` constant tables keyed by rounding mode/precision.
  - `tbl_unf_cc`, `tbl_unf_result`: default underflow-result selection.
  - `tbl_unsupp`: opcode-extension dispatch table for unsupported FPU ops.
  - Many per-op dispatch tables: `tbl_fmul_op`, `tbl_fdiv_op`, `tbl_fadd_op`, `tbl_fsub_op`, `tbl_fcmp_op`, `tbl_fsglmul_op`, `tbl_fsgldiv_op`, `tbl_fdbcc`.
- Scratch/layout aliases:
  - `FP_SCR0`, `FP_SCR1`, `L_SCR*`, `USER_FPSR`, `FPSR_CC`, `FPSR_QBYTE`, `FPCR_ENABLE`, `SRC_*`, `DST_*`, `STAG`, `DTAG`, etc. These are central ABI-like offsets into an exception frame/work area, but their definitions are outside this chunk.

**Dependencies and integration role**
- The chunk depends heavily on helper routines and symbols that are referenced but not defined here: `setox`, `setoxm1`, `_round`, `norm`, `ovf_res`, `unf_res`, `unf_res4`, `fgen_except`, and tag/mask constants such as `ZERO`, `INF`, `DENORM`, `QNAN`, `SNAN`, `neg_mask`, `ovfl_inx_mask`.
- Integration model is consistent:
  - Public `f*` entry points first branch on operand tags (`STAG`, `DTAG`) to fast-path zeros/infinities/NaNs/denormals.
  - Normal operands are scaled into safe exponent ranges (`scale_to_zero_src`, `scale_to_zero_dst`, `scale_sqrt`, `addsub_scaler2`) so hardware `fadd/fmul/fdiv/fsqrt/...` can be used without trapping prematurely.
  - Results are then rescaled, and software exception bookkeeping is applied through `USER_FPSR`, `t_*` helpers, or `fgen_except`.
- `tbl_unsupp` shows this file is also the opcode decoder target for unsupported 68060 FPU instructions, not just a math library.

**Behavioral patterns**
- Transcendental implementations are table/polynomial based and carefully split by magnitude ranges to preserve monotonicity and ulp bounds.
  - `stanh` switches among `x`, `expm1`-based rational form, `exp`-based asymptotic form, and `1 - tiny`.
  - `slogn`/`slognp1` use near-1 odd-polynomial paths and otherwise a `Y = 2^k * F * (1+u)` reconstruction with `LOGTBL`.
  - `stwotox`/`stentox` quantize to `N/64 + r`, fetch `2^(j/64)` from `TEXPTBL`, and approximate `exp(r)`.
- Exception helpers centralize IEEE/FPSR behavior:
  - `t_dz`, `t_operr`, `t_extdnrm`, `t_unfl`, `t_ovfl`, `t_catch`, `t_inx2`, etc.
  - NaN routing is explicit: `res_qnan`, `res_snan`, `src_qnan`, `dst_qnan`, with destination QNaN precedence visible in dyadic cases.
- `smovcr` is effectively a software implementation of `FMOVCR`, including exact/inexact classification by constant and rounding mode.
- `sscale`, `smod`, `srem`, and `_fdbcc` show this file is broader than transcendental functions; it also emulates more complex FPU instructions and condition-code behavior.

**Risks**
- The code is extremely stateful: correctness depends on scratch-frame offsets, saved FPCR/FPSR semantics, and precise stack cleanup (`fmovm` saves/restores, manual pushes/pops).
- Magic constants dominate range checks and table indexing; any mismatch with data layout or exponent encoding would silently corrupt results.
- Denormal handling is especially fragile: many paths normalize mantissas manually with `bfffo`, adjust exponents by hand, and sometimes synthesize exceptional operands (`fp1` EXOP).
- Several operations intentionally re-execute with different rounding modes (`RZ` probes) to disambiguate near-overflow/underflow cases; these are correctness-critical and hard to audit.
- `tbl_unsupp` and related dispatch tables are ABI-sensitive: index meanings must match decoded extension words exactly.

**Study notes**
- Read this chunk in layers:
  1. Operand-class dispatch (`f*` wrappers by `STAG/DTAG`).
  2. Shared exception helpers (`t_*`, `res_*`, NaN/zero/inf loaders).
  3. Scaling helpers (`scale_*`, `addsub_scaler2`).
  4. Per-instruction emulators (`fmul`, `fdiv`, `fadd`, `fsub`, `fsqrt`, etc.).
  5. Higher transcendental routines built on the above (`slogn`, `stwotox`, `stanh`).
- `fp0` is almost always the architectural result register; `fp1` is often the exceptional operand (`EXOP`) return path when traps are enabled.
- The comments are unusually valuable here: many routines include algorithm/accuracy notes that explain why the branching structure and constants look the way they do.

### Chunk 3: `chunk-5660ed393eb4-00003-of-00003`

## `sources/bpf-next/arch/m68k/ifpsp060/src/fpsp.S`

Partial-file notes for the late FPSP emulation core on m68k/68060-class FP exceptions.

**Purpose**
- This chunk implements the bulk of floating-point condition-code emulation and operand marshaling after an FP exception frame is already built in `%a6`.
- It covers `fdbcc`, `ftrapcc`, and `fscc` predicate handling, dynamic/control `fmovm`, effective-address reconstruction, FP operand load/store paths, rounding/denorm/overflow helpers, packed-decimal conversion, and access-error frame synthesis.

**Important symbols and tables**
- Predicate dispatch:
  - `_ftrapcc`, `_fscc` load `EXC_CMDREG(%a6)`, copy stacked FP ccodes into `%fpsr`, then dispatch through `tbl_ftrapcc` / `tbl_fscc`.
  - `fdbcc_*`, `ftrapcc_*`, `fscc_*` handlers mirror Motorola FP condition predicates with explicit NaN/BSUN behavior.
- Trap/BSUN signaling:
  - `fdbcc_false` decrements the Dn loop counter and rewrites `EXC_PC` from `USER_FPIAR + displacement + 4`.
  - `ftrapcc_trap`, `ftrapcc_bsun`, `fscc_bsun` set `SPCOND_FLG(%a6)` to out-of-band flags (`ftrapcc_flg`, `fbsun_flg`) for caller-side frame rewriting.
- `fscc` result storage:
  - `fscc_done` chooses register vs memory destination from `EXC_OPWORD`.
  - Special handling exists for `(An)+` / `-(An)` via `inc_areg` / `dec_areg`; memory write failures branch to `fscc_err`.
- Dynamic `fmovm`:
  - `fmovm_dynamic` decodes a data-register-held FP register mask, computes transfer size from `tbl_fmovm_size`, computes EA via `fmovm_calc_ea`, and handles move-in vs move-out.
  - `tbl_fmovm_convert` reverses the predecrement bit order so all transfer loops can use one canonical FP0..FP7 walk.
- Effective address calculation:
  - `fmovm_calc_ea` and `tbl_fea_mode` implement many 68k addressing modes directly, including indexed and memory-indirect forms (`fcalc_mem_ind`).
  - `_dcalc_ea` and `_calc_ea_fout` repair stacked `<ea>` and address registers for exception frames, especially `(An)+`, `-(An)`, and immediate operands.
- Operand load/store:
  - `_load_fop` handles opclass `000` (FP reg->reg) and `010` (`<ea>`->FP reg), loading `FP_SRC` / `FP_DST` and setting `STAG` / `DTAG`.
  - `fout` handles FP result export to integer regs, memory, extended, double, single, and packed outputs.
- Type/rounding helpers:
  - `set_tag_x`, `set_tag_d`, `set_tag_s` classify operands as `NORM`, `DENORM`, `UNNORM`, `ZERO`, `INF`, `QNAN`, `SNAN`.
  - `norm`, `unnorm_fix`, `_denorm`, `dnrm_lp`, `_round`, `ext_grs`, `unf_res`, `ovf_res`, `dst_sgl`, `dst_dbl` build the internal numeric pipeline.
- Packed-decimal conversion:
  - `get_packed`, `decbin`, `bindec`, `binstr` convert between 80-bit internal format and 68881/68882 packed decimal.
  - `PTENRN`, `PTENRP`, `PTENRM` are pre-rounded power-of-ten tables used to control decimal scaling error.

**Dependencies visible in this chunk**
- Register/memory helpers: `fetch_dreg`, `store_dreg_{b,w,l}`, `inc_areg`, `dec_areg`, `load_fpn{1,2}`, `store_fpreg`.
- External memory/exception hooks referenced in code/comments:
  - `_dmem_read`, `_dmem_write`, `_dmem_read_{byte,word,long}`, `_dmem_write_{byte,word,long}`
  - `_imem_read`, `_imem_read_{word,long}`
  - `_mem_write2`, `_real_access`, `iea_iacc`, `iea_dacc`
- Arithmetic helpers referenced locally or in comments:
  - `norm`, `unnorm_fix`, `bindec`, `decbin`, `unf_res`, `ovf_res`, `_round`
- All routines assume a fixed exception-frame layout with fields like `EXC_OPWORD`, `EXC_CMDREG`, `EXC_EA`, `USER_FPCR/FPSR/FPIAR`, `EXC_FP0..EXC_FP7`, `EXC_DREGS`, `EXC_A7`, `SPCOND_FLG`.

**Integration role**
- This is not generic math code; it is exception-frame surgery plus FP semantic emulation.
- The surrounding FPSP handler appears to call these routines after decoding an unimplemented/unsupported FP instruction, with `%a6` pointing at the synthetic stack frame and some live registers mirrored partly in memory, partly in hardware regs.
- Many routines communicate completion state indirectly by mutating the stacked frame, setting `SPCOND_FLG`, or branching into shared access-error exits rather than returning simple values.

**Risks / tricky behavior**
- NaN/BSUN handling is highly branch-specific. Nonaware predicates often both set `USER_FPSR` BSUN/AIOP bits and optionally still “succeed” functionally; changing any branch polarity would break IEEE-vs-signalling semantics.
- Stack-frame coherence is fragile:
  - `fmovm_dynamic`, `_dcalc_ea`, `_calc_ea_fout`, `restore`, and the `(An)+`/`-(An)` helpers all mutate stacked address-register state.
  - A7 in supervisor mode gets special-case flags (`mia7_flg`, `mda7_flg`) to avoid corrupting exception frames.
- Access-error recovery depends on restoring pre-instruction address-register values before synthesizing `_real_access`; the `restore` path is part of correctness, not cleanup.
- Packed-decimal conversion is numerically delicate:
  - `decbin`/`bindec` explicitly manage rounding mode tables and INEX propagation.
  - There is at least one obvious “punt” path (`sc_mul_err: bra.b sc_mul_err`) that would loop forever if reached.
- Several comments note shared assumptions like “count on `fetch_dreg()` not to alter a0”; these are hidden calling-convention contracts.

**Study notes**
- Read this chunk as three layers:
  1. Instruction emulation frontends: `fdbcc_*`, `_ftrapcc`, `_fscc`, `fmovm_*`, `_load_fop`, `fout`.
  2. Frame/EA/register plumbing: `fmovm_calc_ea`, `_dcalc_ea`, `_calc_ea_fout`, register fetch/store helpers, `restore`.
  3. Numeric representation helpers: tagging, normalization, rounding, underflow/overflow defaults, packed decimal conversion.
- The internal FP format used by helpers is memory-resident extended precision with sign/exponent/mantissa fields accessed through `FTEMP_*`, `FP_SRC_*`, `FP_DST_*`, `FP_SCR*`.
- Many branches are structured around condition-code side effects in the real FPU (`fb*`, `fmov`, `fint`, `ftest`), so this source mixes software emulation with hardware-assisted classification/rounding.
