# Research: sources/bpf-next/arch/arm64/include/asm/smp.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/smp.h`
Purpose: SMP bring-up/shutdown and IPI definitions. It defines CPU boot-status/stuck-reason encodings, logical-map storage, IPI message types, secondary CPU entry data, wakeup hooks, die/park helpers, and stop/crash APIs. Risks: `secondary_data.status` encodes multiple meanings in one field, and `update_cpu_boot_status()` relies on a trailing `dsb(ishst)` for visibility.
