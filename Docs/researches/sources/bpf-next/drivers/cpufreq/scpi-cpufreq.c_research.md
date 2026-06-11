# Research: sources/bpf-next/drivers/cpufreq/scpi-cpufreq.c

Source group: `group-001218-2d77b3d081d5`
Grouped report: `Docs/researches/groups/group-001218-2d77b3d081d5_research.md`

## `sources/bpf-next/drivers/cpufreq/scpi-cpufreq.c`
- Purpose: older ARM SCPI-based cpufreq driver, conceptually similar to the SCMI one but using the `scpi_ops` API and a simpler per-policy `struct scpi_data`.
- Mechanisms: init asks firmware to add OPPs to the CPU device, derives the shared cpumask from `device_domain_id()`, marks OPPs shared, builds a cpufreq table from OPP, and gets the CPU clock for `get`/`target_index` via `clk_get_rate()` and `clk_set_rate()`. Driver registration is done from a platform driver once `get_scpi_ops()` succeeds.
- Risks/study notes: unlike SCMI, fast switching is explicitly disabled and there is no event-based limit handling. The file is mostly glue between SCPI firmware services, OPP core, and the generic cpufreq framework.
