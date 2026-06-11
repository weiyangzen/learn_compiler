# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/sp_private.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/sp_private.h`
Raw SP control and DMEM accessors with bit ops and scalar/block helpers. A major visible risk is that several scalar DMEM helpers ignore the validated `ID` and always use `SP0_ID` in the base-array index, which is harmless only if the platform truly has one SP.
