# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/event_fifo_local.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/event_fifo_local.h`
Defines event endpoint IDs plus hardcoded source/sink/query addresses for SP, ISP, and STR2MIPI event FIFOs. It is the concrete hardware map behind event send/receive helpers; study it with the private API and note that unsupported paths are encoded as all-ones sentinel addresses.
