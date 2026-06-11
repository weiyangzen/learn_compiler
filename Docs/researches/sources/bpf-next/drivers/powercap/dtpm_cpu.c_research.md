# Research: sources/bpf-next/drivers/powercap/dtpm_cpu.c

Source group: `group-003111-d7226dcae3b5`
Grouped report: `Docs/researches/groups/group-003111-d7226dcae3b5_research.md`

## `sources/bpf-next/drivers/powercap/dtpm_cpu.c`
- Purpose/integration: CPU DTPM backend using Energy Model + cpufreq QoS; each performance domain becomes a DTPM leaf whose power range comes from EM perf states and whose cap is enforced via `FREQ_QOS_MAX`.
- Key points/risks: `set_pd_power_limit()` chooses the highest perf state not exceeding the requested domain power and updates the related policy QoS request; live power is estimated from current frequency and scheduler utilization scaling across online CPUs in the EM span. Hotplug support is explicit and timing-sensitive, using different CPUHP states for online vs offline so online-mask-based power accounting stays consistent.
