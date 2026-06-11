# Research: sources/bpf-next/drivers/pmdomain/governor.c

Source group: `group-003095-1a12753607f5`
Grouped report: `Docs/researches/groups/group-003095-1a12753607f5_research.md`

## `sources/bpf-next/drivers/pmdomain/governor.c`
- **Purpose:** Built-in genpd governors that decide whether a device/domain may suspend or power down, and which idle state to choose.
- **Important symbols/configuration:** `default_suspend_ok()` caches effective latency constraints in `gpd_timing_data`; `_default_power_down_ok()` and `__default_power_down_ok()` derive `genpd->state_idx` and `gd->max_off_time_ns`; `cpu_power_down_ok()` adds CPU-latency, `cpuidle`, `next_hrtimer`, and pending-IPI checks. Exported governor objects are `simple_qos_governor`, `pm_domain_always_on_gov`, and `pm_domain_cpu_gov` under `CONFIG_CPU_IDLE`.
- **Dependencies:** Consumes per-device timing data allocated by `core.c`, PM QoS APIs, child-device traversal, cpuidle per-CPU state, and CPU latency QoS.
- **Integration role:** Provider drivers opt into these policies by passing a governor to `pm_genpd_init()`. `core.c` consults `gov->suspend_ok`, `gov->power_down_ok`, and `gov->system_power_down_ok` before switching hardware state.
- **Risks:** Decision quality depends on up-to-date `constraint_changed`, latency measurements, and next-wakeup timestamps; stale data can cause overly aggressive or overly conservative power gating. CPU-domain logic mixes global and per-CPU constraints, so mask/population mistakes would affect suspend depth selection.
- **Study notes:** The key model is “effective off-time budget” minus domain entry/exit latency. For CPU domains, the state chosen by generic QoS filtering is further reduced by hrtimer wakeup distance and latency constraints.
