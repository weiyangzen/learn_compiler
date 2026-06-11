# Research: sources/bpf-next/arch/arc/include/asm/fpu.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/fpu.h`
ARC FPU context-switch header. Under `CONFIG_ARC_FPU_SAVE_RESTORE`, it defines saved-state structures differently for ARCompact vs ARCv2 and declares `fpu_init_task`/`fpu_save_restore`; otherwise those become no-ops. Integration role is task context persistence for optional FP hardware. Risk: layout and semantics differ materially by ISA.
