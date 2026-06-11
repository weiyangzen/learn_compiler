# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/sp_public.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/host/sp_public.h`
SP cell control and DMEM access API analogous to `isp_public.h`, but with 8/16/32-bit DMEM helpers. It is central to host control over the SP processor and memory window. Risks are raw-address programming and the lack of visible range/alignment guarantees.
