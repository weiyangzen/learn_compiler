# Research: sources/bpf-next/drivers/platform/x86/pmc_atom.c

Source group: `group-003091-bcec58ed085f`
Grouped report: `Docs/researches/groups/group-003091-bcec58ed085f_research.md`

## `sources/bpf-next/drivers/platform/x86/pmc_atom.c`
- Purpose: Intel Atom PMC support for Bay Trail/Cherry Trail SoCs. It maps PMC MMIO, exposes debugfs power-state views, registers PMC platform clocks, installs a power-off hook, and adds s2idle diagnostics.
- Important symbols/configuration: `struct pmc_reg_map` and the various `*_map[]` tables decode PMC status bits; `pmc_device` is a global singleton; `byt_data`/`cht_data` carry clock and register-map variants; `pmc_power_off()` drives ACPI PM1 into S5.
- Dependencies/integration: scans PCI devices manually rather than binding as a PCI driver, because the PMC function belongs to an MFD owned elsewhere; integrates with debugfs, suspend/s2idle ACPI helpers, DMI critical-clock quirks, and the `clk-pmc-atom` platform device.
- Risks: global singleton state means no multi-device support; `ioremap()` success is required before any helper works; s2idle diagnostics only log and do not remediate blockers; DMI-based “critical clock” behavior changes downstream clock registration semantics.
- Study notes: mentally split this into five parts: variant tables, low-level MMIO access, debugfs decoders, clock/suspend helpers, and early `device_initcall()` discovery.
