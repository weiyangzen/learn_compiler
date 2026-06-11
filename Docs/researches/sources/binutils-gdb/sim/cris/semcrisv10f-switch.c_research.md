# Research: sources/binutils-gdb/sim/cris/semcrisv10f-switch.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/sim/cris/semcrisv10f-switch.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/sim/cris/semcrisv10f-switch.c/chunk-57148a71a430-00001-of-00002_research.md` |
| 2 | 262144-379050 | `Docs/researches/chunks/sources/binutils-gdb/sim/cris/semcrisv10f-switch.c/chunk-57148a71a430-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-57148a71a430-00001-of-00002`

## `sources/binutils-gdb/sim/cris/semcrisv10f-switch.c`

Purpose: machine-generated CGEN semantics dispatcher for the CRIS v10f simulator. This chunk sets up direct-threaded labels/switch dispatch and implements a large first slice of per-instruction execution handlers: moves, compares, arithmetic, special-register transfers, memory/register block moves, branches/returns, and the start of multiply semantics.

Important symbols/configuration:
- `DEFINE_LABELS` builds `labels[]`, mapping `CRISV10F_INSN_*` enum values to computed-goto labels and storing them in `CPU_IDESC(...).sem_fast_lab` / `sem_full_lab`.
- `DEFINE_SWITCH` emits the main semantic dispatcher. `FAST_P`, `WITH_SCACHE_PBB`, and `WITH_SCACHE_PBB_CRISV10F` select fast/full tracing behavior and whether execution chains directly between handlers.
- Core execution scaffolding is `SEM_ARG`, `ARGBUF`, `SEM_ARGBUF`, `SEM_NEXT_VPC`, `NEXT(vpc)`, `CASE(...)`, and branch helpers like `SEM_BRANCH_INIT`, `SEM_BRANCH_VIA_ADDR`, `SEM_BRANCH_FINI`.
- Operand decoding comes from per-format field unions (`sfmt_add_b_r`, `sfmt_moveq`, `sfmt_bound_m_b_m`, `sfmt_movem_*`, etc.) accessed via `FLD(...)`.
- CPU state is manipulated through macros/helpers: `GET_H_GR`, `SET_H_GR`, `GET_H_RAW_GR_PC`, `GET_H_SR`, `SET_H_SR`, `GETMEMQI/HI/SI`, `SETMEMQI/HI/SI`, plus status bits `h_cbit`, `h_nbit`, `h_zbit`, `h_vbit`, `h_xbit`, `h_pbit`.
- Prefix-sensitive addressing is explicit via `GET_H_INSN_PREFIXED_P()`, `SET_H_INSN_PREFIXED_P`, and `CPU(h_prefixreg_pre_v32)`.

Dependencies:
- Tightly coupled to the CGEN simulator framework and CRIS CPU model; nearly every operation is macro-driven rather than plain C logic.
- Uses simulator services such as `sim_engine_invalid_insn`, `crisv10f_pbb_before/after/begin/chain/cti_chain`, and `cgen_rtx_error`.
- Depends on ABI-visible register layout conventions: general registers, special registers, flag bits, PC update rules, and instruction sizes (`2/4/6` byte stepping in `SEM_NEXT_VPC`).

Integration role:
- This file is the executable semantics layer between decoded instructions (`idesc` + `ARGBUF`) and the simulated CPU state.
- It is responsible for correct flag behavior, memory side effects, post-increment addressing, prefix handling, and control-flow redirection for CRIS v10f instructions.
- `abuf->written` records side-effect masks for some handlers, suggesting downstream use by tracing, caching, or writeback bookkeeping.

Risks:
- Generated, repetitive flag-update code is hard to audit manually; subtle generator bugs would replicate across many instructions.
- Prefix/post-increment behavior is nontrivial: many handlers choose between normal source/destination registers and prefixed addressing state, so regressions here would affect many memory forms.
- Special-register moves encode policy inline; some registers are read-only, some are partially written/read, and unsupported cases raise `cgen_rtx_error`.
- `SBFS` is explicitly unimplemented in this chunk.
- This is only a partial file view; `MULS_D` is cut off mid-handler, so later semantics are not visible.

Study notes:
- The file is easiest to understand by instruction families rather than linearly: `move*`, `cmp*`, `add*`, `sub*`, `movem*`, special-register transfers, then multiply.
- Signed vs unsigned variants are implemented mostly by changing extension/truncation helpers (`EXTQISI`, `EXTHISI`, `ZEXTQISI`, `ZEXTHISI`) before shared arithmetic/flag patterns.
- Byte/word register writes preserve untouched upper bits via `GET_H_RAW_GR_PC` + mask/or; dword writes replace the whole register.
- Many arithmetic/compare/test instructions implement CRIS carry/zero-extension chaining through `h_xbit` and then clear `h_xbit` plus `insn-prefixed-p` at the end.
- Control-flow instructions worth special attention in this chunk: `MOVEPCR`, `RET_TYPE`, `ADDCPC`, `ADDSPCPC`, and `MOVEM_M_PC`.

### Chunk 2: `chunk-57148a71a430-00002-of-00002`

## `sources/binutils-gdb/sim/cris/semcrisv10f-switch.c` (chunk 2/2)

- **Purpose:** This chunk is the execution half of a large semantic switch for the CRIS v10f simulator. Each `CASE (sem, INSN_...)` implements one decoded instruction by reading operands from `ARGBUF`, updating CPU/register/memory state, advancing `vpc`, and emitting trace data.

- **Important symbols/patterns:** `SEM_ARG`, `ARGBUF`, `SEM_NEXT_VPC`, `NEXT (vpc)`, and per-case `FLD(...)` macros tie execution to decoded instruction formats. State access is through helpers/macros such as `GET_H_GR`/`SET_H_GR`, `GET_H_SR`/`SET_H_SR`, `GETMEMQI/HI/SI`, `CPU (h_*bit)`, `CPU (h_prefixreg_pre_v32)`, `GET_H_INSN_PREFIXED_P`/`SET_H_INSN_PREFIXED_P`, and `CGEN_TRACE_RESULT`. Byte/word register writes preserve upper bits via `GET_H_RAW_GR_PC` plus masking/or-ing.

- **Visible instruction families:**  
  `MULU_[B/W/D]` compute widened unsigned products, store low 32 bits in `Rd`, high 32 bits in special register `SR[7]`, and derive flags from the full `DI` result.  
  `MSTEP`, `DSTEP`, `ABS`, `AND*`, `OR*`, `XOR`, `SWAP`, `ASR/LSR/LSL`, `BTST`, `BTSTQ`, `BOUND*`, `SCC`, and `LZ` implement core ALU/bit operations across register, memory, and PC-literal forms.  
  `SETF`/`CLEARF` directly manipulate flag bits from a bitmask operand.  
  `BCC_*`, `BA_*`, `JUMP_*`, and `BREAK` handle control flow using branch helpers.  
  `ADDO*`, `BDAP*`, `DIP*`, `ADDI_ACR_*`, and `BIAP_PC_*` build prefixed addresses into `h_prefixreg_pre_v32` and mark the next instruction as prefixed.

- **Dependencies/integration role:** The chunk depends on the CGEN-generated simulator framework and CRIS-specific runtime hooks visible here: `crisv10f_branch_taken`, `crisv10f_break_handler`, `cris_flush_simulator_decode_cache`, `SEM_BRANCH_*`, `SEM_BRANCH_VIA_CACHE`, and `SEM_BRANCH_VIA_ADDR`. Integration-wise, this is the instruction executor that consumes decoded fields and enforces ISA-accurate side effects, including instruction length (`2/4/6` byte `SEM_NEXT_VPC` steps), post-increment addressing, prefix semantics, and condition-code behavior.

- **Risks:** The code is highly repetitive and macro-heavy; manual edits here are brittle and likely belong in the generator/spec, not this generated switch. Flag ordering matters: many ops compute `zbit` using the previous `xbit`, then clear `xbit` afterward, so reordering changes semantics. Prefixed memory forms sometimes redirect the architectural destination from `Rd` to the address/base register when `GET_H_INSN_PREFIXED_P()` is set and post-increment is absent; this is easy to miss in `and-m`, `or-m`, and `bound-m`. Shift-count semantics are ISA-specific rather than C-native: arithmetic right shifts clamp via `(cnt & 32) ? 31 : (cnt & 31)`, while logical shifts zero the result when bit 5 is set. `SWAP` and some `move [PC+]/[SP+]` prefixed forms explicitly error on unsupported combinations with `cgen_rtx_error`.

- **Study notes:** The condition-code decoder is duplicated in `BCC_B`, `BCC_W`, and `SCC`; if you need CRIS branch semantics, this chunk is a good ground truth. `LZ` is implemented as a fully unrolled leading-zero count by repeated sign checks and left shifts; for input `0`, it will count all 32 positions. Prefix-producing instructions are central to later memory/control-flow behavior, and `BDAPQPC` additionally flushes the simulator decode cache, which signals that prefixed PC-derived execution affects cached decode assumptions.
