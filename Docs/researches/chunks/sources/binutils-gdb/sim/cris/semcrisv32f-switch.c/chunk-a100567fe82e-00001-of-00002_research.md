## `sources/binutils-gdb/sim/cris/semcrisv32f-switch.c`

- **Purpose**: Machine-generated CGEN semantics for the CRISv32f GNU simulator. This chunk builds the dispatch machinery and implements a large prefix of per-instruction execution handlers, including virtual control handlers, register/memory moves, compares, arithmetic, special-register moves, `movem`, `lapc`, `addi`, `neg`, and `test`.

- **Important symbols/configuration**:
  - `DEFINE_LABELS` emits the enum-to-label table for computed-goto dispatch, filling `CPU_IDESC(...).sem_fast_lab` or `.sem_full_lab`.
  - `DEFINE_SWITCH` emits the main semantic dispatcher. Execution mode is shaped by `FAST_P`, `WITH_SCACHE_PBB`, `WITH_SCACHE_PBB_CRISV32F`, and GCC computed-goto support.
  - Core runtime macros/functions: `SEM_SEM_ARG`, `SEM_ARGBUF`, `SEM_NEXT_VPC`, `NEXT`, `CASE`, `BREAK`, `GET_H_GR`, `SET_H_GR`, `GETMEM*`, `SETMEM*`, `GET_H_SR`, `SET_H_SR`, `GET_H_SUPR`, `SET_H_SUPR`, `GET_H_PREFIXREG_V32`, `GET_H_INSN_PREFIXED_P`, `SET_H_INSN_PREFIXED_P`.
  - Typed arithmetic is explicit via `QI`/`HI`/`SI` plus helpers like `EXTQISI`, `ZEXTHISI`, `ADDCSI`, `SUBCQI`; flag writes target `h_nbit`, `h_zbit`, `h_cbit`, `h_vbit`, `h_xbit`, and sometimes `h_pbit`.
  - `abuf->written` is used in many handlers as a side-effect bitmask for register/memory writes.

- **Dependencies**:
  - Relies on the CGEN simulator runtime and CRIS CPU model definitions for register state, decoded fields (`abuf->fields.*`), memory access, tracing, and error reporting (`cgen_rtx_error`, `sim_engine_invalid_insn`).
  - PBB/scache integration depends on `crisv32f_pbb_before/after/begin/chain/cti_chain`.
  - Instruction decoding is external; this file assumes operand fields and immediates are already unpacked into `ARGBUF`.

- **Integration role**:
  - This is the execution core between decode and CPU state mutation. Each `CASE` advances `vpc`, performs operand fetches, writes back registers/memory/special registers, updates condition flags, and clears prefix state.
  - Virtual instructions (`INSN_X_*`) coordinate invalid-instruction handling and parallel/basic-block execution boundaries.
  - Memory forms consistently honor CRIS prefixed addressing and optional post-increment, often selecting between base register and destination register through generated ternaries.

- **Notable implementation patterns in this chunk**:
  - Move-family handlers preserve upper register bits for byte/word writes and normalize flags in a consistent “move” pattern.
  - Compare/test handlers compute result only for flags; writes are suppressed with `((void) 0); /*nop*/`.
  - Many arithmetic handlers use carry-in only when `h_xbit` is set; `addc` explicitly sets `h_xbit = 1` first.
  - `movem` handlers are fully unrolled across GPRs 0..15, so semantics are fixed in generated code rather than loop-driven.
  - Special-register moves encode access policy inline: some SRs are read-only on write, some read back as byte/word-masked values, and unsupported accesses trap with `cgen_rtx_error`.

- **Risks / review notes**:
  - Because the file is generated and heavily macroized, debugging semantic bugs is difficult; effective fixes likely belong in the CGEN description, not here.
  - Flag logic is duplicated across hundreds of handlers; any generator bug would replicate broadly.
  - Prefixed-addressing expressions are hard to reason about, especially where destination selection depends on `GET_H_INSN_PREFIXED_P()` and `f_memmode`; these are high-risk spots for subtle aliasing/writeback mistakes.
  - Special-register store paths include CRISv32-specific gating on `GET_H_V32_V32()`, `h_xbit`, and `h_pbit`; this is architecturally important and easy to misread because memory writes may be conditionally suppressed while `cbit` is still updated.
  - Chunk ends mid-handler (`INSN_MOVE_R_M_D_M`), so coverage here is only partial.

- **Study notes**:
  - Read this file as generated templates by instruction family, not hand-written logic.
  - Start from the repeated skeleton: fetch fields, compute `vpc`, load operands, mutate architectural state, update flags, clear prefix state.
  - To understand any one instruction, identify its `sfmt_*` decode struct, then track the `GET_H_*`/`SET_H_*` and `GETMEM*`/`SETMEM*` calls.
  - For architecture behavior, the most informative visible clusters are:
    - `move*` for partial-width register semantics and prefix reset,
    - `cmp*`/`test*` for flag behavior,
    - `move_*spr*` for special-register access rules,
    - `movem*` for bulk register transfer ordering.
