# Research: sources/bpf-next/arch/powerpc/kernel/tm.S

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/tm.S`
- Purpose: low-level PowerPC transactional memory save/restore paths. `tm_enable`, `tm_disable`, `tm_save_sprs`, `tm_restore_sprs`, `tm_abort`, `tm_reclaim`, and `__tm_recheckpoint` manipulate TM SPRs and checkpointed thread state during context switch and fault recovery.
- Important symbols/config: heavy use of `thread_struct`/`pt_regs` offsets, PACA scratch fields, `TRECLAIM`/`TRECHKPT`, and `CONFIG_VSX`/`CONFIG_ALTIVEC` gates for FP/VR/VSR save macros. It explicitly toggles MSR bits (`TM`, `FP`, `VEC`, `VSX`, `RI`, `EE`) and stores TAR/DSCR/AMR/PPR/TEXASR/TFHAR/TFIAR.
- Integration/risk/study notes: tightly coupled to `traps.c` TM-unavailable handlers and scheduler restore paths; correctness depends on exact stack/PACA layout and recoverability rules while `MSR_RI=0`. The bug traps show invariants worth studying first: reclaim expects suspended state, recheckpoint expects `TEXASR_FS` set and non-transactional MSR before `TRECHKPT`.
