# Research: sources/bpf-next/drivers/platform/x86/intel_scu_wdt.c

Source group: `group-003088-68fd7b375601`
Grouped report: `Docs/researches/groups/group-003088-68fd7b375601_research.md`

## `sources/bpf-next/drivers/platform/x86/intel_scu_wdt.c`
Purpose: small platform-device library that instantiates an Intel MID watchdog device and wires its IRQ mapping on Tangier-class systems. Important symbols: static `wdt_dev`, `tangier_probe()`, CPU match table keyed on `INTEL_ATOM_SILVERMONT_MID`, and `intel_mid_wdt_pdata` carrying the probe callback. Dependencies/integration: uses x86 CPU ID matching at init time, IOAPIC GSI-to-IRQ mapping helpers, and platform data from `intel-mid_wdt.h`; it does not implement the watchdog itself, only registers the platform device consumed elsewhere. Study notes: arch init/exit ordering matters here because the device is registered very early via `arch_initcall()`.
