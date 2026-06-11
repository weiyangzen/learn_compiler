# Research: sources/bpf-next/drivers/power/sequencing/core.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/sequencing/core.c`
Purpose: core 2024 power-sequencing framework that lets providers expose named targets built from reusable dependency-tracked “units,” and lets consumers request/match/power them.

Important symbols/config: private types `pwrseq_device`, `pwrseq_target`, `pwrseq_unit`, and `pwrseq_desc`; registration APIs `pwrseq_device_register()` / `devm_pwrseq_device_register()`; consumer APIs `pwrseq_get()`, `pwrseq_power_on()`, `pwrseq_power_off()`, `pwrseq_put()`. Dependency graphs are validated for cycles with `pwrseq_check_target_deps()` and a radix tree; runtime state uses per-unit `enable_count`, a device `state_lock`, a device `rw_lock`, and a global `pwrseq_sem` around the custom `pwrseq` bus.

Dependencies/integration: providers supply `match`, per-unit `enable/disable`, and per-target `post_enable`; consumers match against registered providers through the bus. `CONFIG_DEBUG_FS` adds a `pwrseq` debugfs dump of targets, units, dependency names, and enable counts.

Risks/study notes: most complexity is in reference counting and error unwinding when enabling/disabling nested dependencies; providers must make callbacks idempotent and sleep-safe. A good study path is: registration setup, matching path, `pwrseq_unit_enable()/disable()` recursion, then how `post_enable` is run after dropping `state_lock`.
