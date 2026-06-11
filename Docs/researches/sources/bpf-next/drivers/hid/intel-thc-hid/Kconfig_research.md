# Research: sources/bpf-next/drivers/hid/intel-thc-hid/Kconfig

Source group: `group-001870-3b285e40d144`
Grouped report: `Docs/researches/groups/group-001870-3b285e40d144_research.md`

## `sources/bpf-next/drivers/hid/intel-thc-hid/Kconfig`
Purpose: Kconfig surface for the Intel Touch Host Controller stack and its QuickSPI/QuickI2C HID transport drivers. Important configuration: `INTEL_THC_HID` is the base tristate gated by `X86_64 && PCI && ACPI` and selects `SGL_ALLOC`; `INTEL_QUICKSPI` and `INTEL_QUICKI2C` depend on it.

Dependencies/integration: controls whether the THC core object and child transport modules are built. Risks/study notes: module split implies transport drivers cannot stand alone; help text documents hardware intent but visible config dependencies are fairly strict and platform-specific.
