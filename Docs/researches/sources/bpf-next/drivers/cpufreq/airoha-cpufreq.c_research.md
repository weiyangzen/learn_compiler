# Research: sources/bpf-next/drivers/cpufreq/airoha-cpufreq.c

Source group: `group-001214-7c34821f61e1`
Grouped report: `Docs/researches/groups/group-001214-7c34821f61e1_research.md`

## `sources/bpf-next/drivers/cpufreq/airoha-cpufreq.c`
Purpose: thin platform wrapper that prepares OPP/power-domain context for Airoha SoCs, then instantiates the generic `cpufreq-dt` driver. Important symbols are `struct airoha_cpufreq_priv`, the no-op `airoha_cpufreq_config_clks_nop()`, PM-domain attach data, `dev_pm_opp_set_config()`, and module init that matches specific machine compatibles before registering a synthetic platform device. Dependencies include OPP core, PM domain list attachment, `cpufreq-dt.h`, CPU device 0, and platform-device composition. Integration role: adapts generic cpufreq-dt to SoCs where OPP should not program clocks directly and where a required performance power domain must be attached. Risks/study notes: only CPU0’s device is configured because CPUs share the same OPP table; probe creates another platform device, so init/remove ordering is central to cleanup correctness.
