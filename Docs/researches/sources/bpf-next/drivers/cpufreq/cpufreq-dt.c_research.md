# Research: sources/bpf-next/drivers/cpufreq/cpufreq-dt.c

Source group: `group-001215-c1147a389567`
Grouped report: `Docs/researches/groups/group-001215-c1147a389567_research.md`

## `sources/bpf-next/drivers/cpufreq/cpufreq-dt.c`
Purpose: generic DT/OPP-based cpufreq driver that uses OPP tables, clocks, and optional regulators to implement standard policy switching.

- Important symbols:
  - `struct private_data` tracks one shared-policy group: CPU mask, `cpu_dev`, cpufreq table, and OPP/regulator ownership.
  - Global `priv_list` maps CPUs to shared policy data.
  - `dt_cpufreq_early_init()` is the substantial setup path: choose regulator name, register it with OPP, discover sharing CPUs, add OPP tables, and build the cpufreq table.
- Runtime path: `set_target()` is intentionally small and delegates actual frequency changes to `dev_pm_opp_set_rate()`.
- Dependencies: clocks, OPP core, optional regulators, cpufreq core, platform data from `cpufreq-dt.h`.
- Integration role:
  - Common backend used directly on many DT systems.
  - Also reused indirectly by platform-specific bootstrap drivers like Armada 37xx/8K via `platform_device_register_data()`.
- Risks:
  - Shared policy grouping depends on OPP-sharing metadata or fallback heuristics; wrong grouping would corrupt policy semantics.
  - The driver keeps a process-wide `priv_list`, so teardown correctness matters for reprobe/unload paths.
  - Early-init tolerates runtime-populated OPPs except `-EPROBE_DEFER`; that flexibility can complicate failure analysis.
- Study notes: most platform specificity lives in OPP tables and shared-CPU metadata, not in this driver’s code.
