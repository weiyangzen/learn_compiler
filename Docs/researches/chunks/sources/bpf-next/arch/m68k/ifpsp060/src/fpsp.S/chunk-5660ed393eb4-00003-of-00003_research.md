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
