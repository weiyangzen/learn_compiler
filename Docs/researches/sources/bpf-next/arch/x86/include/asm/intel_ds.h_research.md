# Research: sources/bpf-next/arch/x86/include/asm/intel_ds.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/intel_ds.h`
Defines Intel Debug Store/PEBS buffer sizing, threshold constants, and the `debug_store` memory layout plus per-CPU instance declaration. It is performance-monitoring state plumbing; the structural layout is important because hardware writes directly into these buffers.
