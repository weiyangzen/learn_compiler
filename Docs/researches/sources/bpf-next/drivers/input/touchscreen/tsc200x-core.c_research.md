# Research: sources/bpf-next/drivers/input/touchscreen/tsc200x-core.c

Source group: `group-002037-3d93abffb902`
Grouped report: `Docs/researches/groups/group-002037-3d93abffb902_research.md`

## `sources/bpf-next/drivers/input/touchscreen/tsc200x-core.c`
- Purpose: shared core for TSC2004/TSC2005 controllers, covering input reporting, pressure computation, pen-up timing, reset/ESD recovery, sysfs selftest, and suspend/resume handling.
- Important symbols/config: exported `tsc200x_regmap_config`; `tsc200x_irq_thread()` bulk-reads `X/Y/Z1/Z2`, filters invalid/stale samples, computes pressure from `x * (z2 - z1) / z1`, updates pen state, and rearms `penup_timer`; DT properties include `ti,x-plate-ohms`, `ti,esd-recovery-timeout-ms`, and `wakeup-source`; optional `reset` GPIO and `vio` regulator are required by probe logic.
- Dependencies: `regmap`, `input/touchscreen`, IRQ threading, timers, delayed work, GPIO, regulators, PM core.
- Integration role: `tsc200x_probe()` is called by the bus-specific wrappers, sets up the shared input device and IRQ, exports `tsc200x_groups` for sysfs `selftest`, and exports `tsc200x_pm_ops`.
- Risks/study notes: `tsc200x_start_scan()`/`stop_scan()` do not check return values from register writes or command callbacks; stale-sample suppression on first pen-down is SPI-oriented but shared by both buses; ESD recovery depends on reset GPIO presence and a valid watchdog timeout.
