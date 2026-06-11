# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/gp_device_local.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/gp_device_local.h`
Defines local GP register offsets and the flat `gp_device_state_s` snapshot struct. It complements the absolute-address global header with local register-bank offsets; risk is mainly maintenance drift between the commented global addresses and the active local offsets.
