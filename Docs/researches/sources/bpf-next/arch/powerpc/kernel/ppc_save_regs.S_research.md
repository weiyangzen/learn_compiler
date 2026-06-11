# Research: sources/bpf-next/arch/powerpc/kernel/ppc_save_regs.S

Source group: `group-000822-18a65d8d54d8`
Grouped report: `Docs/researches/groups/group-000822-18a65d8d54d8_research.md`

## `sources/bpf-next/arch/powerpc/kernel/ppc_save_regs.S`
- Purpose: snapshots current register state into a `pt_regs`-like buffer for debugging/introspection.
- Important symbols/config: single exported entry `ppc_save_regs`; PPC32 uses `stmw`, PPC64 uses `SAVE_GPRS` and records `SOFTE` from PACA.
- Dependencies: `STACK_INT_FRAME_REGS` offsets/macros, PACA softirq mask on PPC64, LR save-area conventions.
- Integration role: utility assembly routine for callers that need an approximate current register image without entering via a normal exception path.
- Risks: comment explicitly notes it does not capture the caller’s caller accurately because the immediate caller has already executed its prologue.
- Study notes: it synthesizes a partial exception frame in-place rather than triggering an actual trap.
