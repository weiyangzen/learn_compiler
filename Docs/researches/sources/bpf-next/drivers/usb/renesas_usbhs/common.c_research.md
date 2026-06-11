# Research: sources/bpf-next/drivers/usb/renesas_usbhs/common.c

Source group: `group-003449-38c1f44de1f8`
Grouped report: `Docs/researches/groups/group-003449-38c1f44de1f8_research.md`

## `sources/bpf-next/drivers/usb/renesas_usbhs/common.c`
- Purpose: shared controller core for Renesas USBHS: low-level register helpers, system/bus control, hotplug orchestration, SoC match/probe/remove, and suspend/resume.
- Important symbols/config: `usbhs_read/write/bset()`, `usbhs_sys_*()`, `usbhs_usbreq_*()`, `usbhs_set_device_config()`, `usbhsc_power_ctrl()`, `usbhsc_hotplug()`, `usbhs_probe()`, runtime-PM/clock/reset handling, and `usbhs_of_match`.
- Dependencies/integration: binds platform callbacks from SoC-specific `*_plat_info`, integrates extcon role hints, initializes `pipe`, `fifo`, and `mod` sublayers, and switches between autonomy and runtime-powered hotplug models.
- Risks/study notes: probe ordering is delicate because registers are touched before final power policy is established; hotplug role selection can reject mismatched extcon cable/ID state; remove explicitly `devm_free_irq()`s a devm-requested IRQ to synchronize teardown before freeing internals.
