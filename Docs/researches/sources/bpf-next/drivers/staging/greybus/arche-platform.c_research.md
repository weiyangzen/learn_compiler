# Research: sources/bpf-next/drivers/staging/greybus/arche-platform.c

Source group: `group-003316-e070d19f23f8`
Grouped report: `Docs/researches/groups/group-003316-e070d19f23f8_research.md`

## `sources/bpf-next/drivers/staging/greybus/arche-platform.c`
- Purpose: parent Arche platform driver that powers the SVC side, handles wake-detect IRQ sequencing, populates APB child devices, and exposes a platform `state` sysfs knob.
- Important symbols: `struct arche_platform_drvdata`, wake-detect state machine `enum svc_wakedetect_state`, `arche_platform_coldboot_seq()`, `arche_platform_fw_flashing_seq()`, `arche_platform_poweroff_seq()`, PM notifier, threaded IRQ handlers.
- Dependencies/integration: controls child APBs via `device_for_each_child(..., apb_poweroff/apb_cold_boot)`, optionally toggles `usb3613_hub_mode_ctrl()`, uses DT GPIOs/clocks, and registers the APB child driver via `arche_apb_init()`.
- Risks: wake-detect behavior is timing-sensitive and encoded in IRQ state transitions around a 30 ms pulse width; race analysis matters here. Error paths after partial state changes do limited rollback. The driver relies on name parsing and device-tree layout for parent/child sequencing.
- Study notes: runtime “active” means SVC ref clock enabled and reset deasserted; APBs are only cold-booted later from the threaded wake IRQ or explicit state transitions.
