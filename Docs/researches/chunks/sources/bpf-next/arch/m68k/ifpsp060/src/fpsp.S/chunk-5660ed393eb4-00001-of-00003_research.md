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
