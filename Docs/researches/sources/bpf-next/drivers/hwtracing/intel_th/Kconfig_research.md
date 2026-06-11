# Research: sources/bpf-next/drivers/hwtracing/intel_th/Kconfig

Source group: `group-001904-52fab8b140af`
Grouped report: `Docs/researches/groups/group-001904-52fab8b140af_research.md`

## `sources/bpf-next/drivers/hwtracing/intel_th/Kconfig`
- Purpose: Kconfig menu for Intel Trace Hub core and subdevices.
- Important symbols/configuration: top-level `INTEL_TH`; transport/probe glue options `INTEL_TH_PCI` and `INTEL_TH_ACPI`; subdevice options `INTEL_TH_GTH`, `INTEL_TH_STH`, `INTEL_TH_MSU`, `INTEL_TH_PTI`; debug option `INTEL_TH_DEBUG`.
- Dependencies/integration: establishes build-time feature matrix and required dependencies (`PCI`, `ACPI`, `STM`, `MMU`, `DEBUG_FS`), with `if INTEL_TH` gating the submenu.
- Risks/study notes: `INTEL_TH_MSU` selects both the storage-unit driver and an additional sink module in the Makefile; the help text makes clear that ACPI mode is host-debugger oriented with limited local controls.
