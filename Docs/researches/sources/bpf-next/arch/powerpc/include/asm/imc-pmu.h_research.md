# Research: sources/bpf-next/arch/powerpc/include/asm/imc-pmu.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/imc-pmu.h`
- Purpose: definitions for in-memory counters (IMC) PMU support, including nest/core/thread/trace domains.
- Important symbols: DT compat strings, LDBAR masks and enable bits, control-block offsets, structs `imc_mem_info`, `imc_events`, `trace_imc_data`, `imc_pmu`, `imc_pmu_ref`, IMC type/domain enums, APIs `init_imc_pmu()`, `thread_imc_disable()`, `get_max_nest_dev()`, `unregister_thread_imc()`.
- Dependencies/integration: depends on perf, OF, IO, and OPAL; `imc_pmu.attr_groups` are laid out explicitly for sysfs attribute groups.
- Risks/study notes: trace IMC record format is fixed-width big-endian hardware data; masking macros like `IMC_TRACE_RECORD_VAL_HVPR()` interpret specific bits of trace records.
