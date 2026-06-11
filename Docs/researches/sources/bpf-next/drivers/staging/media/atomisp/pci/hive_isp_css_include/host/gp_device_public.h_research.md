# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/gp_device_public.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/gp_device_public.h`
Host API for a generic-purpose device block, with opaque `gp_device_state_t`, a state getter, and raw register load/store. Integration is basic control/status access through `gp_device_ID_t`. Note the type asymmetry: store takes `unsigned int reg_addr`, load takes `hrt_address`, which is a small interface inconsistency worth checking in implementations.
