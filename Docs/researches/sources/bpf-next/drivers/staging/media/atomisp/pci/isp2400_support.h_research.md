# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp2400_support.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp2400_support.h`
Small host-support header for ISP2400 memory access and vector typedef compatibility. It defines fallback pointer typedefs for host builds and convenience macros for DMEM/VMEM/VAMEM master-port addressing and stores. Integration role is portability glue between Hive-generated hardware headers and host code. Risk: macro-heavy interface can obscure underlying memory spaces.
