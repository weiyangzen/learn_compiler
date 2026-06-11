# Research: sources/bpf-next/drivers/net/ethernet/amd/hplance.h

Source group: `group-002386-a482205d3fbf`
Grouped report: `Docs/researches/groups/group-002386-a482205d3fbf_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/hplance.h`
Purpose/integration: Minimal HP Lance board-definition header with DIO register offsets, status/interrupt bits, and offsets for LANCE regs, RAM, and NVRAM. `hplance.c` uses it to interpret the board shell around the generic 7990 core.
Risks/study notes: The interesting ABI detail is the nibble-per-byte MAC storage in NVRAM and the `LE_ACK` handshake requirement for every register access. This header is small but essential for understanding why `hplance.c` does so much polling around simple register writes.
