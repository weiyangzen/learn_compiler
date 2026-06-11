# Research: sources/bpf-next/drivers/dma/amd/ptdma/ptdma.h

Source group: `group-001258-ba6b3f03d112`
Grouped report: `Docs/researches/groups/group-001258-ba6b3f03d112_research.md`

## `sources/bpf-next/drivers/dma/amd/ptdma/ptdma.h`
- Purpose: shared PTDMA internal ABI; defines register offsets/bit masks, queue sizes, descriptor formats, device/queue/channel/command structures, and inline interrupt helpers.
- Dependencies/integration: central contract for PTDMA core, PCI, DMAengine glue, debugfs, and AE4 reuse; especially important symbols are `CMD_Q_LEN`, `SUPPORTED_INTERRUPTS`, `struct pt_cmd_queue`, `struct pt_device`, and `struct ptdma_desc`. Risks/study notes: bitfield descriptor members assume compiler layout/endian compatibility, and both `MAX_CMD_QLEN` and `CMD_Q_LEN` exist with different values, which matters because AE4-visible code uses both.
