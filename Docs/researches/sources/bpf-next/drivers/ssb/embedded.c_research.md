# Research: sources/bpf-next/drivers/ssb/embedded.c

Source group: `group-003314-9224f5aa4ccb`
Grouped report: `Docs/researches/groups/group-003314-9224f5aa4ccb_research.md`

## `sources/bpf-next/drivers/ssb/embedded.c`
- Purpose: embedded/SoC-oriented glue for watchdog registration, generic GPIO wrappers, and PCI BIOS fixup/IRQ mapping delegation across SSB buses.
- Important symbols: `ssb_watchdog_timer_set`, `ssb_watchdog_register`, exported `ssb_gpio_*` wrappers, `ssb_pcibios_plat_dev_init`, and `ssb_pcibios_map_irq`.
- Dependencies/integration: wraps ChipCommon or EXTIF implementations under one bus-level API; for GigE it iterates all buses via `ssb_for_each_bus_call` and delegates to `driver_gige.c`.
- Configuration role: watchdog paths require an available chipcommon/extif core; GigE fixups are compiled only with `CONFIG_SSB_DRIVER_GIGE`.
- Risks: many helpers silently choose one backend or warn if neither exists; behavior is bus-global and lock-based, so misuse outside embedded SoC assumptions may be surprising.
- Study notes: this file is thin but important because it exposes the exported platform-facing helpers used outside the SSB driver cluster.
