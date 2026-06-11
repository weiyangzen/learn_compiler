# Research: sources/bpf-next/drivers/cpufreq/scmi-cpufreq.c

Source group: `group-001218-2d77b3d081d5`
Grouped report: `Docs/researches/groups/group-001218-2d77b3d081d5_research.md`

## `sources/bpf-next/drivers/cpufreq/scmi-cpufreq.c`
- Purpose: cpufreq driver over ARM SCMI performance protocol, using firmware-provided OPPs and asynchronous frequency commands. Per-policy state is `struct scmi_data` with domain id, OPP count, shared-CPU mask, and a frequency QoS request for SCMI-imposed max limits.
- Mechanisms: init resolves the SCMI perf domain from CPU DT (`clocks` or `"perf"` power-domain), finds CPUs sharing that domain, adds dynamic OPPs with `perf_ops->device_opps_add()`, initializes a cpufreq table from OPP, enables fast-switch if firmware supports it, and registers for `SCMI_EVENT_PERFORMANCE_LIMITS_CHANGED` to update `policy->constraints`. Runtime uses `perf_ops->freq_set()`/`freq_get()`.
- Risks/study notes: several behaviors are firmware-driven and can differ per platform: transition latency, rate limiting, fast switch, power scale, and event notifications. The interaction between SCMI sharing masks and OPP sharing masks is the key integration detail.
