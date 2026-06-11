# Research: sources/bpf-next/arch/loongarch/include/asm/cpu.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/cpu.h`
Raw architectural CPU identification and feature-bit definitions. It encodes PRID company/series/product masks, maps IDs to core names via `id_to_core_name()`, defines ISA-level flags, and assigns numbered feature bits that later become `LOONGARCH_CPU_*` masks. Integration role is as the canonical feature namespace; risks are mostly ABI drift if hardware specs change.
