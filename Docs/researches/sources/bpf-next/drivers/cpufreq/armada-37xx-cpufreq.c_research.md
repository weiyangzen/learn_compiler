# Research: sources/bpf-next/drivers/cpufreq/armada-37xx-cpufreq.c

Source group: `group-001215-c1147a389567`
Grouped report: `Docs/researches/groups/group-001215-c1147a389567_research.md`

## `sources/bpf-next/drivers/cpufreq/armada-37xx-cpufreq.c`
Purpose: platform-specific DVFS setup for Marvell Armada 37xx, programming north-bridge DVFS levels and AVS tables, then delegating runtime policy control to the generic `cpufreq-dt` driver.

- Important symbols:
  - Register definitions for NB DVFS and AVS blocks.
  - `struct armada_37xx_dvfs` describes one base-frequency family: max CPU rate, per-load divider table, and per-load AVS values.
  - Singleton `armada37xx_cpufreq_state` caches regmap state for suspend/resume and cleanup.
- Core flow:
  - Finds syscon regmaps for clocks/NB PM/AVS.
  - Disables DVFS, computes AVS values from current L0 voltage, programs per-load voltage and divider tables, registers OPPs for the four load levels, re-enables hardware DVFS, then creates a `cpufreq-dt` platform device with suspend/resume callbacks.
- Dependencies: regmap/syscon, clocks, OPP core, platform device creation for `cpufreq-dt`.
- Integration role: hardware bring-up/shim layer; runtime governor interaction happens through `cpufreq-dt`.
- Risks:
  - File-global singleton means only one instance/platform context is supported.
  - Several setup functions are `__init` and assume one-time boot sequencing.
  - AVS calculations embed board/SoC-specific voltage heuristics; errors here affect stability rather than just policy behavior.
- Study notes: understanding this driver means separating “hardware ladder setup” from “cpufreq runtime.” The latter is intentionally outsourced.
