# Research: sources/bpf-next/include/linux/mfd/core.h

Source group: `group-003774-7007ae947668`
Grouped report: `Docs/researches/groups/group-003774-7007ae947668_research.md`

## `sources/bpf-next/include/linux/mfd/core.h`
- Purpose: generic Linux MFD framework header defining `struct mfd_cell`, helper macros, and the device registration API.
- Important symbols: `MFD_CELL_*` macro family for declarative child descriptions; `struct mfd_cell` fields covering naming, resources, platform data, ACPI/OF matching, software nodes, PM behavior, and parent-supply remapping; APIs `mfd_add_devices()`, `mfd_remove_devices()`, `devm_mfd_add_devices()`.
- Dependencies/integration: depends on `platform_device`; this header is the common substrate used by essentially all MFD core drivers in this manifest subset.
- Risks: `struct mfd_cell` copies become platform data of generated devices, so pointer lifetimes matter. Resource coordinates may be relative to parent, which is convenient but easy to misunderstand. `ignore_resource_conflicts` and `pm_runtime_no_callbacks` are power-user switches that can hide integration bugs if misused.
- Study notes: this is the architectural backbone for the rest of the MFD headers here. Understanding `mfd_cell` explains how PMIC/display/audio cores fan out into child drivers.
