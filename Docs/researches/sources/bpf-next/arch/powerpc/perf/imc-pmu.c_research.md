# Research: sources/bpf-next/arch/powerpc/perf/imc-pmu.c

Source group: `group-000839-38258da2f174`
Grouped report: `Docs/researches/groups/group-000839-38258da2f174_research.md`

## `sources/bpf-next/arch/powerpc/perf/imc-pmu.c`
- Purpose: large multi-domain PMU implementation for In-Memory Collection counters across nest, core, thread, and trace modes.
- Important symbols/config: global/per-domain refcounts (`nest_imc_refc`, `core_imc_refc`, `trace_imc_refc`, `imc_global_refc`), per-CPU memory backing (`thread_imc_mem`, `trace_imc_mem`), device-tree event ingestion (`update_events_in_group()`), and different PMU op tables selected by `update_pmu_ops()`.
- Dependencies: relies on OPAL IMC calls, device tree properties, CPU hotplug, per-core/thread topology helpers, and `struct imc_pmu` / `imc_mem_info` definitions from external headers.
- Integration role: dynamically creates PMU event sysfs attributes from firmware/device tree data, allocates backing memory for hardware to write into, manages enable/disable via OPAL, and arbitrates mutually exclusive IMC modes.
- Risks: very stateful code with multiple shared refcounts, CPU-hotplug migration, and mode exclusivity; several paths depend on current CPU/thread/core identity and can fail awkwardly during hotplug; cleanup is fragmented and assumes certain registration order.
- Study notes: understand it by domain: nest/core are counting PMUs with OPAL-managed memory, thread uses LDBAR updates per CPU, trace turns memory records into perf samples via `dump_trace_imc_data()`.
