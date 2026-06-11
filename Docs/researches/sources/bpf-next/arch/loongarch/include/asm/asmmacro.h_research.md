# Research: sources/bpf-next/arch/loongarch/include/asm/asmmacro.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/asmmacro.h`
Large macro library for context save/restore and vector/FPU state management in assembly. Key pieces are `cpu_save_nonscratch`, `fpu_*`, `lsx_*`, `lasx_*`, `la_abs`, and the 32/64-bit `TASK_STRUCT_OFFSET`; it depends on thread offsets, register-name headers, and ISA feature config such as `CONFIG_CPU_HAS_LBT`. Integration role is trap/context-switch/FP save paths; study the ordering constraints in CSR/FCC/FPR saves and note the fragility around hard-coded offsets and scratch-register usage.
