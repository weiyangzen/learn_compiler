# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/gp_device_global.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/gp_device_global.h`
Central GP-device MMIO map for IRQ request, stream-switch control, input-switch LUTs, and sync-generator/input-selector registers. Many host modules depend on these absolute offsets, so this file is effectively shared hardware ABI; the risk is total if any address drifts, because there is no validation layer here.
