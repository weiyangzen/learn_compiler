# Research: sources/bpf-next/drivers/cpufreq/cpufreq-dt-platdev.c

Source group: `group-001215-c1147a389567`
Grouped report: `Docs/researches/groups/group-001215-c1147a389567_research.md`

## `sources/bpf-next/drivers/cpufreq/cpufreq-dt-platdev.c`
Purpose: early boot helper that decides whether to instantiate a `cpufreq-dt` platform device based on machine compatibility and DT OPP style.

- Important symbols: `allowlist[]` forces creation for legacy platforms, often with OPP v1; `blocklist[]` suppresses creation where some other cpufreq path is expected; `cpu0_node_has_opp_v2_prop()` detects `operating-points-v2`.
- Dependencies: OF machine matching, CPU node lookup, platform-device registration, and `cpufreq-dt.h` for optional per-platform data payload.
- Integration role: glue between firmware description and the generic `cpufreq-dt` driver; it is not a cpufreq driver itself.
- Risks:
  - Platform behavior is table-driven and static; correctness depends on these allow/block lists staying aligned with actual platform support.
  - If a platform migrates bindings or adds a dedicated driver, stale allowlist/blocklist entries could create the wrong device.
- Study notes: this file explains why some DT systems get `cpufreq-dt` automatically while others rely on dedicated drivers or explicit registration.
