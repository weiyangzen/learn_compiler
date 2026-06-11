# Research: sources/bpf-next/arch/powerpc/platforms/cell/spufs/spu_save_crt0.S

Source group: `group-000843-2cbf0c281a1f`
Grouped report: `Docs/researches/groups/group-000843-2cbf0c281a1f_research.md`

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/spu_save_crt0.S`
- Purpose: SPU-side assembly entry for context save, primarily responsible for dumping all 128 GPRs before calling `main`.
- Important symbols: `regs_spill`; `_start`; loops saving GPRs; fallback `exit` that does `stop 0x0`.
- Dependencies/config: SPU assembly and `SIZEOF_SPU_SPILL_REGS`.
- Integration role: low-level front-end for `spu_save.c` firmware.
- Risks: correctness depends on register dump ordering/layout matching `struct spu_lscsa`; if `main` returns, it is treated as error.
- Study notes: unlike restore crt0, this file is simpler because save completion is a normal stop-and-signal from C code.
