# Research: sources/bpf-next/drivers/watchdog/nv_tco.c

Source group: `group-003515-450f3ebdba82`
Grouped report: `Docs/researches/groups/group-003515-450f3ebdba82_research.md`

## `sources/bpf-next/drivers/watchdog/nv_tco.c`
Legacy NVIDIA TCO watchdog driver that wraps PCI hardware scanning inside a synthetic platform device/driver, then exposes `/dev/watchdog` via miscdevice operations. Hardware programming revolves around `nv_tco.h` macros, `seconds_to_ticks()`, `tco_timer_set_heartbeat()`, and chipset setup in `nv_tco_getdevice()` that disables TCO SMI and flips the reboot-enabling SMBUS bit. Risks/study notes: it is old pre-watchdog-core code, globally singleton, depends on manual PCI enumeration rather than a real pci_driver, and timeout granularity is constrained by 0.6-second ticks and the 6-bit TCO timer field.
