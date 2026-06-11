# Research: sources/bpf-next/arch/sparc/kernel/ivec.S

Source group: `group-000888-b06865d45377`
Grouped report: `Docs/researches/groups/group-000888-b06865d45377_research.md`

## `sources/bpf-next/arch/sparc/kernel/ivec.S`
Purpose: sparc64 interrupt-vector trap handler, including cross-call fast path. Important symbols: `do_ivec`, `ASI_INTR_R`, `ASI_INTR_RECEIVE`, `ivector_table_pa`, `TRAP_LOAD_IRQ_WORK_PA`, `PIL_DEVICE_IRQ`. Dependencies: physical `ino_bucket` layout, per-CPU trap block irq work pointer, cross-call protocol using interrupt data registers. Integration role: receives hardware vector packets, either queues a bucket onto the per-CPU IRQ worklist and raises a softint, or jumps directly to an xcall target encoded in the interrupt payload. Risks/study notes: the distinction between normal IVEC and xcall is based on `KERNBASE` comparison of the first payload word; that protocol must stay synchronized with sender code.
