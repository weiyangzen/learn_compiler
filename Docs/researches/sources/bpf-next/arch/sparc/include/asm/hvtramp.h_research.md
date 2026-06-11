# Research: sources/bpf-next/arch/sparc/include/asm/hvtramp.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/hvtramp.h`
Purpose: SPARC64 hypervisor-trampoline descriptor ABI. Important symbols: `struct hvtramp_mapping`, `struct hvtramp_descr`, field-offset macros, `hv_cpu_startup()`. Dependencies: hypervisor startup assembly/code elsewhere. Integration role: defines the memory layout passed to CPU startup trampoline code. Risks/study notes: packed offset constants imply assembly consumers; structure growth must preserve contract.
