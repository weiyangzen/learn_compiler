# Research: sources/bpf-next/drivers/hwmon/gxp-fan-ctrl.c

Source group: `group-001884-b9e28aaead2b`
Grouped report: `Docs/researches/groups/group-001884-b9e28aaead2b_research.md`

## `sources/bpf-next/drivers/hwmon/gxp-fan-ctrl.c`
Purpose: simple MMIO hwmon driver for an HPE GXP fan controller, exposing per-fan enable/fault status and per-fan PWM duty registers.

Important symbols/configuration: `struct gxp_fan_ctrl_drvdata` stores three mapped regions: base PWM registers, platform register block `plreg`, and function block `fn2`; `fan_installed()`, `fan_failed()`, and `fan_enabled()` derive status from bitmaps and a platform power bit; channel tables define eight fan channels and eight PWM channels.

Dependencies/integration: platform driver with DT match `"hpe,gxp-fan-ctrl"`, using named MMIO resources and the modern `hwmon_chip_info` interface. Reads/writes are direct `readb/readl/writeb` on mapped registers.

Risks: `fan_enabled()` and PWM reads suppress values when platform power is off, so userspace sees zeros rather than stale hardware state. No locking is used, relying on simple byte-sized MMIO semantics. The driver assumes fixed eight-channel hardware from the static channel info.

Study notes: very small, good reference for a minimal modern hwmon driver. Visibility, read, and write logic cleanly map onto hwmon attr types.
