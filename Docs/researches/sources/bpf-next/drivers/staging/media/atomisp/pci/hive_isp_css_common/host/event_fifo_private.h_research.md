# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/event_fifo_private.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/host/event_fifo_private.h`
Implements event wait, conditional wait, token receive/send, and pending/can-send queries via MMIO FIFO accesses. Risks are mainly semantic: query-bit polarity is inverted (`!_hrt_get_bit`), reads/writes are blocking by hardware contract, and unsupported IDs are only caught by asserts.
