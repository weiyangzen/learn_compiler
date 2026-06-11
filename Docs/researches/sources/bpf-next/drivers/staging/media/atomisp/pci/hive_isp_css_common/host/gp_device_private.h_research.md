# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/gp_device_private.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/gp_device_private.h`
Raw GP-device register load/store helpers using byte-addressed offsets with alignment asserts. This file is the transport layer for GP-device users; it differs from many other blocks by treating `reg_addr` as a byte offset, not a register index.
