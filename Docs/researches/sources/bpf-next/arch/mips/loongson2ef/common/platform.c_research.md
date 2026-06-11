# Research: sources/bpf-next/arch/mips/loongson2ef/common/platform.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/common/platform.c`
Purpose: conditionally registers a `loongson2_cpufreq` platform device. `loongson2_cpufreq_init()` checks `current_cpu_data.processor_id` against `PRID_REV_LOONGSON2F` and returns `-ENODEV` for older chips. Integration role is minimal device instantiation gated by CPU revision.
