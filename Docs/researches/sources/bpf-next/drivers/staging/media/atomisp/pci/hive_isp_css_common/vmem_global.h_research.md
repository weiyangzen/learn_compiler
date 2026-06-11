# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/vmem_global.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/vmem_global.h`
Exports VMEM size/element-bit/alignment constants from the ISP definition and conditionally exposes `pvector`. It is a small shared identity header; the main dependency is that `isp.h` must provide the vector types/constants.
