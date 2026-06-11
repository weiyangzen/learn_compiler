# Research: sources/bpf-next/arch/mips/include/asm/mach-loongson64/kernel-entry-init.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/kernel-entry-init.h`
Purpose: Loongson64 early assembly hooks for ELPA enablement, store-fill buffer enable, SMP secondary setup, and kexec secondary wait logic via per-core mailbox registers. It depends on PRID decoding and CP0 registers, integrating boot assembly with Loongson3-specific core behavior. Risks/study: PRID-based branching is subtle, especially the different mailbox encoding for Loongson-3B vs 3A generations.
