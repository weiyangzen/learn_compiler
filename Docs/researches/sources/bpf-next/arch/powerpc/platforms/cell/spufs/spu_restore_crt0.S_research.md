# Research: sources/bpf-next/arch/powerpc/platforms/cell/spufs/spu_restore_crt0.S

Source group: `group-000843-2cbf0c281a1f`
Grouped report: `Docs/researches/groups/group-000843-2cbf0c281a1f_research.md`

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/spu_restore_crt0.S`
- Purpose: SPU-side startup/exit assembly wrapper for restore firmware.
- Important symbols: `regs_spill` buffer; `_start`; `exit/_exit`; `exit_fini/_exit_fini`; loop restoring GPRs 16-127, then GPRs 0-15, then `stop SPU_RESTORE_COMPLETE`.
- Dependencies/config: SPU assembly, `SIZEOF_SPU_SPILL_REGS`, and the conventions assumed by `spu_restore.c`.
- Integration role: provides the register-save layout and final architectural exit path that `spu_restore.c` patches at runtime.
- Risks: runtime-patched trailing instructions mean instruction alignment and code size are ABI-critical; comments indicate exact step numbers in the restore sequence.
- Study notes: pair with `spu_restore.c`; the C code handles DMA/control state, this file handles raw register image restoration.
