# Research: sources/bpf-next/drivers/misc/uacce/Kconfig

Source group: `group-002311-34176466022f`
Grouped report: `Docs/researches/groups/group-002311-34176466022f_research.md`

## `sources/bpf-next/drivers/misc/uacce/Kconfig`
- Purpose: build-time switch for the UACCE accelerator-userland framework.
- Important configuration: `config UACCE` is a tristate, depends on `IOMMU_API`, and documents the UAPI header `include/uapi/misc/uacce/uacce.h` plus `Documentation/misc-devices/uacce.rst`.
- Integration role: gates compilation of the `uacce` core and any accelerator drivers depending on it.
- Risks: the only visible dependency is `IOMMU_API`; hardware-specific runtime requirements are not encoded here.
- Study notes: the help text makes clear the design intent: kernel manages setup/control, user processes access accelerator datapaths directly.
