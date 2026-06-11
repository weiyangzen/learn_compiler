# Research: sources/bpf-next/drivers/hwtracing/stm/ftrace.c

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/stm/ftrace.c`
- STM source driver exporting ftrace output through STM.
- Important symbols: static `stm_ftrace` source, `stm_ftrace_write()` as `trace_export.write`, dynamic channel count `roundup_pow_of_two(num_possible_cpus())`.
- Dependencies/integration: depends on trace export API and generic STM source registration; per-CPU channeling assumes downstream allocation can satisfy that width.
- Risks/study notes: writes happen with preemption disabled, so `stm_source_write()` must stay lightweight.
