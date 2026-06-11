## `sources/bpf-next/arch/m68k/ifpsp060/src/pfpsp.S`

Partial-view notes for chunk `0-262144` only.

- **Purpose:** Motorola 68060 FPSP assembly implementing software handling for FPU exceptions and unsupported FP operations. This chunk is the front half of the package: entry table/callout stubs, exception handlers, effective-address emulation, FP move emulation, operand classification, scaling/rounding helpers, and part of arithmetic emulation (`fmul` begins here).

- **Important symbols/configuration:**
  - `_060FPSP_TABLE` is the ABI-facing branch table. Offsets like `_off_ovfl`, `_off_done`, `_off_imr`, `_off_dmw` define indirect call targets for OS integration.
  - `_fpsp_done`, `_real_*`, `_imem_read*`, `_dmem_*` are small stubs that indirect through `_060FPSP_TABLE`; this is the main decoupling layer between package code and platform handlers/memory helpers.
  - Large `set` block defines stack-frame layout (`EXC_*`, `USER_FP*`, scratch slots), FP tags (`NORM`, `DENORM`, `SNAN`, etc.), FPSR/FPCR bit masks, vector offsets, and rounding/precision constants. These are effectively the file’s internal ABI.
  - Constant data includes `PI`, `PIBY2`, `TWOBYPI`, `T1`, `T2`, overflow-result tables, `tbl_unsupp`, `tbl_fmovm_size`, and `tbl_fmovm_convert`.

- **Main integration role in this chunk:**
  - Exception entrypoints:
    - `_fpsp_ovfl`, `_fpsp_unfl`: emulate disabled overflow/underflow, synthesize exceptional operands when enabled, and redirect to `_real_ovfl`, `_real_unfl`, `_real_inex`, or `_real_trace`.
    - `_fpsp_unsupp`: handles unimplemented data types/formats, including packed paths and opclass 3 move-outs.
    - `_fpsp_effadd`: emulates unimplemented effective-address forms, including immediate extended/packed operands and `fmovm`.
    - `_fpsp_operr`, `_fpsp_snan`, `_fpsp_inex`, `_fpsp_dz`, `_fpsp_fline`: repair saved operands and/or emulate missing move-out side effects before tail-calling OS handlers.
  - Instruction decoding is driven by `EXC_OPWORD`/`EXC_CMDREG` bit extraction and `tbl_unsupp` dispatch.
  - The code updates system exception frames in-place, including vector offsets, stacked PC/SR, and special supervisor-stack cases like `-(a7)` / `(a7)+`.

- **Visible dependencies:**
  - External/helper symbols referenced in this chunk include `_imem_read`, `_imem_read_word`, `_imem_read_long`, `_dmem_read`, `_dmem_write`, `_dmem_write_{byte,word,long}`, `load_fpn1`, `load_fpn2`, `store_fpreg`, `store_dreg_{b,w,l}`, `fetch_dreg`, `decbin`, `bindec`, `inc_areg`, `dec_areg`, `restore`, and OS callouts `_real_*`.
  - Arithmetic helpers are shared internally across handlers: `fix_skewed_ops`, `unnorm_fix`, `set_tag_x/d/s`, `norm`, `_denorm`, `_round`, `ovf_res`, `unf_res`, `dst_sgl`, `dst_dbl`, `fout`, `fmovm_dynamic`, `fmovm_ctrl`, `fmovm_calc_ea`.

- **Notable implementation details:**
  - `fix_skewed_ops` and `funimp_skew` compensate for 68060 hardware quirks where saved single/double operands in exception state are not in canonical extended format.
  - `fout` centralizes FP register-to-memory/data-register emulation for opclass 3, including integer conversions, s/d/x/packed stores, exception synthesis, and access-error handoff.
  - `fmovm_dynamic`/`fmovm_calc_ea` implement full effective-address decoding, including indexed/memory-indirect addressing and supervisor-stack special handling.
  - Rounding/denormal code is explicit bit-level software FP work: `dnrm_lp`, `_round`, `ext_grs`, `norm`, `unf_res`, `ovf_res`.

- **Risks / maintenance hazards:**
  - Very high coupling to exact 68060 exception-frame layout and FPU save-frame encoding; small offset mistakes would silently corrupt control flow or trap state.
  - Many special cases for supervisor mode and stack-pointer EA modes (`mia7_flg`, `mda7_flg`) manually rewrite exception frames; these are brittle.
  - Several comments acknowledge hardware bugs or imperfect behavior, e.g. bogus underflow on smallest normalized multiply and “incorrect” packed/SNAN handling in some enabled-exception paths.
  - `tbl_unsupp` contains many self-referential placeholders for unsupported transcendentals; callers must not dispatch unsupported opcodes into those entries without higher-level guarding.
  - The chunk ends mid-routine (`fmul_unfl_ena` path), so arithmetic-emulation behavior is incomplete from this view.

- **Study notes:**
  - Read this file in layers:
    1. `_060FPSP_TABLE` and the `_real_*`/memory stubs to understand the package ABI.
    2. Stack layout/constants (`EXC_*`, `USER_FP*`, tag/mask definitions).
    3. Exception handlers (`_fpsp_*`) as state machines that decode instruction class, emulate, then either normalize state or synthesize a new exception.
    4. Shared helpers: operand repair/tagging, EA calculation, move-out emulation, rounding/denorm.
  - The code uses `%a6` frame-relative storage as its working context; following `FP_SRC`, `FP_DST`, `USER_FPSR`, and `EXC_EXTWPTR` is the fastest way to track handler flow.
  - `tbl_unsupp` is the core opcode-to-emulation dispatch table for opclass 0/2 math in this reduced package; unsupported transcendentals are intentionally absent here.
