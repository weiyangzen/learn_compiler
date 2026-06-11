# Research: sources/bpf-next/arch/arm/kernel/head-common.S

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/head-common.S`
Purpose: shared early-boot support used by MMU and NOMMU heads. Important symbols/config: `__vet_atags`, `__mmap_switched`, `__lookup_processor_type`, error printers/loops, and boot-time data table `__mmap_switched_data`. Dependencies/integration: bridges from pre-MMU assembly into C `start_kernel`, saving processor/machine/atags state on the way. Risks/study: this is early-boot critical-path code; only a tiny environment is valid here.
