# Research: sources/bpf-next/arch/xtensa/include/asm/smp.h

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/smp.h`
Purpose: Xtensa SMP declarations. Key symbols: `raw_smp_processor_id`, `start_info`, IPI APIs, secondary CPU bringup/hotplug hooks. Integration role: CPU startup, cross-call IPIs, and hotplug paths depend on these entry points. Risks/study notes: only present under `CONFIG_SMP`; ownership and startup stack handoff are elsewhere.
