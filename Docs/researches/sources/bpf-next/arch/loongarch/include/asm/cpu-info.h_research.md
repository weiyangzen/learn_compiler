# Research: sources/bpf-next/arch/loongarch/include/asm/cpu-info.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/cpu-info.h`
Defines `struct cpuinfo_loongarch` and cache-descriptor metadata. Key fields include options, ISA level, TLB/cache geometry, topology (`core`, `package`, `global_id`), address widths, watchpoint counts, and per-CPU alignment to `SMP_CACHE_BYTES`; helpers expose sibling detection and ASID mask access. This is the runtime hardware-description backbone; study it alongside `cpu-features.h` and cache headers.
