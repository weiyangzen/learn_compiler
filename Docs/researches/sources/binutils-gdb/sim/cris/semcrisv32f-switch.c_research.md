# Research: sources/binutils-gdb/sim/cris/semcrisv32f-switch.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/sim/cris/semcrisv32f-switch.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/sim/cris/semcrisv32f-switch.c/chunk-a100567fe82e-00001-of-00002_research.md` |
| 2 | 262144-379839 | `Docs/researches/chunks/sources/binutils-gdb/sim/cris/semcrisv32f-switch.c/chunk-a100567fe82e-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a100567fe82e-00001-of-00002`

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

### Chunk 2: `chunk-a100567fe82e-00002-of-00002`

## `sources/binutils-gdb/sim/cris/semcrisv32f-switch.c`

This chunk is the back half of a large semantic dispatch switch for the CRIS v32f simulator. Each `CASE (sem, INSN_...)` block implements one decoded instruction by reading operands from `ARGBUF`, mutating simulated CPU/register/memory state, updating condition flags, tracing results, and advancing or redirecting `vpc`. The file is clearly macro-generated or CGEN-driven rather than hand-written.

**Important symbols and patterns**
- `SEM_ARG`, `SEM_ARGBUF`, `SEM_NEXT_VPC`, `NEXT(vpc)`, `SEM_BRANCH_*`: simulator dispatch/flow-control scaffolding.
- `ARGBUF *abuf` with per-format `#define FLD(f) abuf->fields...`: decoded operand access depends on instruction format.
- `GET_H_GR` / `SET_H_GR`, `GET_H_SR` / `SET_H_SR`, `CPU(h_*bit)`, `SET_H_*`: register and flag accessors for simulator state.
- `GETMEMQI/HI/SI`, `SETMEMSI`: memory side effects for byte/word/dword forms.
- `CGEN_TRACE_RESULT(...)`: per-side-effect tracing hook; `written` bitmask records modified architectural outputs for some instructions.
- `GET_H_INSN_PREFIXED_P()` and `GET_H_PREFIXREG_V32()`: prefix-addressing state used by `addo*`/`addi-acr*` and many memory forms; most ordinary instructions explicitly clear this state afterward.

**Visible instruction families**
- Multiply: `INSN_MULS_{B,W,D}` and `INSN_MULU_{B,W,D}` compute 64-bit products in `DI`, store low 32 bits to a general register and high 32 bits to `SR[7]`, then update `cbit/nbit/zbit/vbit`.
- Arithmetic/logical scalar ops: `MCP`, `DSTEP`, `ABS`, `AND*`, `OR*`, `XOR`, `BOUND*`, `BTST*`, `LZ`.
- Shift/bit manipulation: `SWAP`, `ASRR_*`, `ASRQ`, `LSRR_*`, `LSRQ`, `LSLR_*`, `LSLQ`.
- Control flags and exception state: `SETF`, `CLEARF`, `RFE`, `SFE`, `RFN`, `RFG`, `HALT`, `BREAK`.
- Branch/jump/call forms: `BCC_*`, `BA_*`, `JAS_*`, `JASC_*`, `BAS_*`, `BASC_*`, `JUMP_P`, plus helper-driven flow ops like `FIDXI`, `FTAGI`, `FIDXD`, `FTAGD`.
- Prefix/address computation: `ADDOQ`, `ADDO_*`, `ADDO_C*`, `ADDI_ACR_*` populate `prefixreg` and set `insn-prefixed-p` instead of completing a normal data op.

**Dependencies and integration role**
- This code depends heavily on CGEN-style helper macros and simulator runtime helpers such as `crisv32f_branch_taken`, `cris_flush_simulator_decode_cache`, `crisv32f_halt_handler`, `crisv32f_break_handler`, `crisv32f_rfg_handler`, and the `fidx*/ftag*` handlers.
- It sits at the instruction-execution boundary: decoder output is already in `abuf`, and these cases translate that into concrete architectural state transitions for the CRIS simulator.

**Risks / things to watch**
- Extensive repetition across `.b/.w/.d` variants increases the chance of width-specific drift. The byte/word forms preserve untouched upper register bits via `GET_H_RAW_GR_ACR`; dword forms overwrite the full register.
- Prefix-state handling is subtle. Most cases clear `xbit` and `insn-prefixed-p`; `addo*`/`addi-acr*` deliberately leave prefix state armed for the next instruction.
- Memory forms choose destination register with expressions like `((ANDIF (GET_H_INSN_PREFIXED_P (), NOTSI (FLD (f_memmode)))) ? ...)`, which is compact but hard to audit.
- Branch condition decoding is open-coded repeatedly for `BCC_*` and `SCC`; any condition-code bug would need fixing in multiple places unless generation source is changed.
- `SWAP` is especially opaque: a 16-way `swapcode` dispatch with nested bit-permutation expressions and explicit runtime errors for invalid codes.
- `LZ` is implemented as 32 repeated conditional left shifts rather than a loop or intrinsic; correct but cumbersome to inspect.

**Study notes**
- Read these cases as templates: operand fetch, compute temp(s), write architectural result, update flags, clear prefix/xbit unless the instruction is itself prefix-producing, then `NEXT(vpc)` or branch.
- For CRIS flag behavior, this chunk shows `zbit` often depends on previous `xbit` (`((CPU (h_xbit)) ? (CPU (h_zbit)) : (1))` or similar), so “zero” semantics are not plain overwrite-on-zero.
- `written` matters mainly for memory/post-increment/branch bookkeeping; not every state write sets it.
- The helper-backed control-flow instructions are the key non-local effects in this chunk; exact trap/cache semantics are delegated out and not visible here.
