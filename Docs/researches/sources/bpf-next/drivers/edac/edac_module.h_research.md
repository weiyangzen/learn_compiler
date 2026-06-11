# Research: sources/bpf-next/drivers/edac/edac_module.h

Source group: `group-001280-b1d6f6d90999`
Grouped report: `Docs/researches/groups/group-001280-b1d6f6d90999_research.md`

## `sources/bpf-next/drivers/edac/edac_module.h`
- Purpose: private EDAC core header aggregating internal subsystem APIs and config-dependent wrappers.
- Important symbols: prototypes for MC sysfs, EDAC device sysfs, workqueue control, debugfs helpers, PCI parity/sysfs helpers; debugfs wrappers become inline no-ops when `CONFIG_EDAC_DEBUG` is off.
- Dependencies: includes `acpi/ghes.h`, `edac_mc.h`, `edac_pci.h`, `edac_device.h`; this is the internal glue header shared across EDAC drivers.
- Integration role: normalizes cross-file linkage and hides feature gating (`CONFIG_EDAC_DEBUG`, `CONFIG_PCI`) behind shared declarations/macros.
- Risks: the `#else CONFIG_PCI` path uses empty macros for function-like APIs, so type checking disappears there; callers must tolerate those compile-time elisions.
- Study notes: this file defines the surface area the rest of the EDAC tree relies on; useful starting point for tracing subsystem boundaries.
