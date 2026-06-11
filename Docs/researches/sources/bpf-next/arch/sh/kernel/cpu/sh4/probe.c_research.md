# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4/probe.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4/probe.c`
- SH-4/SH-4A CPU probe reading `PVR/PRR/CVR` to classify CPU type, family, feature flags, and cache geometry. It also derives optional L2 cache parameters for SH-4A parts.
- Integration role is foundational `boot_cpu_data` population used by clocks, perf, cache, and platform code. Risk is the large switch over magic IDs; unknown revisions fall through with partially generic defaults.
