# Research: sources/bpf-next/drivers/misc/ocxl/Kconfig

Source group: `group-002308-daba3d22370e`
Grouped report: `Docs/researches/groups/group-002308-daba3d22370e_research.md`

## `sources/bpf-next/drivers/misc/ocxl/Kconfig`
- Purpose: build-time configuration for OpenCAPI coherent accelerator support.
- Important configuration: `CONFIG_OCXL` is `tristate`, depends on `HOTPLUG_PCI_POWERNV`, selects `OCXL_BASE`, defaults to module; `OCXL_BASE` selects `PPC_COPRO_BASE`.
- Integration role: gates the whole OCXL driver stack on POWER/OpenCAPI-capable systems.
- Risks: architecture dependence is strong; nothing here is portable outside POWERNV.
- Study notes: the help text clearly distinguishes OCXL from IBM CAPI/CXL support.
