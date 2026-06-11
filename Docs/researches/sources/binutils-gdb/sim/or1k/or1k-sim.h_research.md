# Research: sources/binutils-gdb/sim/or1k/or1k-sim.h

Source group: `group-000634-4e6a7cffcf5f`
Grouped report: `Docs/researches/groups/group-000634-4e6a7cffcf5f_research.md`

## `sources/binutils-gdb/sim/or1k/or1k-sim.h`

Purpose: public simulator support header for the OpenRISC backend. It defines register numbering conventions, nop codes, SPR addressing helpers, simulator-private CPU state, and prototypes for runtime/model helper functions.

Important symbols/configuration:
- GDB-visible register numbers: `PPC_REGNUM` 32, `PC_REGNUM` 33, `SR_REGNUM` 34.
- NOP opcode meanings for `l.nop`, including `NOP_EXIT`, `NOP_REPORT`, `NOP_PUTC`, `NOP_EXIT_SILENT`, plus several codes that may be recognized elsewhere.
- SPR layout helpers:
  - `NUM_SPR 0x20000`
  - `SPR_GROUP_SHIFT 11`
  - `SPR_GROUP_FIRST(group)` and `SPR_ADDR(group,index)` for encoded SPR addresses.
- `GETTWI`/`SETTWI` alias typed word access helpers to CGEN memory macros.
- `struct or1k_sim_cpu` stores:
  - `or1k_misc_profile`
  - raw `spr[NUM_SPR]`
  - delay-slot state bits `next_delay_slot` and `delay_slot`
  - conditional `OR1K32BF_CPU_DATA cpu_data` behind `#ifdef WANT_CPU_OR1K32BF`

Dependencies/integration role:
- Includes `symcat.h`; relies heavily on simulator-wide types/macros such as `SIM_DESC`, `sim_cpu`, `USI`, `UWI`, `BI`, `SEM_PC`, `IDESC`, `CGEN_FPU`.
- Exposes the entry points implemented in `or1k.c` and model support implemented/generated elsewhere.
- The CPU-arch-data layout defined here is the backing store used by accessor macros like `OR1K_SIM_CPU(cpu)`.

Risks:
- The comment warns that conditional struct members depend on `WANT_CPU_*` defines; code that assumes a stable layout across translation units could break.
- `spr[NUM_SPR]` is large and raw; accesses need external bounds and semantic discipline.
- The header advertises more nop codes than the visible runtime implementation handles.
- Raw SPR helpers and field helpers expose low-level mutation paths that bypass higher-level validation.

Study notes:
- This header is the contract between generated CPU code and handwritten simulator support.
- The most important conceptual pieces are the raw SPR array, delay-slot flags, and the function prototypes that bridge generated semantics with handwritten runtime behavior.
