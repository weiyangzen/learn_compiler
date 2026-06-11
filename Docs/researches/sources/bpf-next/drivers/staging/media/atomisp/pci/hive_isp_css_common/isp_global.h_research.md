# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/isp_global.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/isp_global.h`
Core ISP architectural constants: PMEM/VMEM sizing, control/scalar register numbers, state bits, sink-bit routing, and some ISP2401 BAMEM aliases. It is foundational across ISP, VMEM, and memory helpers; the study focus is that many logically different sinks share the same register index and depend entirely on the bit position constants.
