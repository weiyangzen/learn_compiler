# Research: sources/bpf-next/drivers/dpll/zl3073x/core.c

Source group: `group-001277-b8bd24544d36`
Grouped report: `Docs/researches/groups/group-001277-b8bd24544d36_research.md`

## `sources/bpf-next/drivers/dpll/zl3073x/core.c`
Purpose: central device bring-up, regmap-backed register I/O, periodic monitoring, mailbox/HW-register helpers, chip ID detection, and lifecycle start/stop for all child DPLLs. Important symbols/config: `zl3073x_regmap_config`, `zl3073x_read/write_u{8,16,32,48}()`, `zl3073x_mb_op()`, `zl3073x_dev_start()/stop()`, `zl3073x_dev_probe()`, and periodic work updating refs/channels/measurements every 500 ms. Integration: glues regmap, devlink, DPLL registration, flash support, synth/ref/out/channel caches, and workqueue monitoring; risks are lock-sensitive multi-register accesses, endian/width conversion correctness, and the design choice to expose only devlink when firmware readiness bit is unset.
