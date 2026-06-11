# Research: sources/bpf-next/drivers/net/ethernet/intel/igbvf/regs.h

Source group: `group-002515-f4fa8c11772b`
Grouped report: `Docs/researches/groups/group-002515-f4fa8c11772b_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igbvf/regs.h`
- Purpose: VF MMIO register offsets and register access macros.
- Important symbols/config: register addresses for control/status, interrupt registers, queue descriptor rings (`RDBAL/RDLEN/RXDCTL`, `TDBAL/TDLEN/TXDCTL`), stats counters, and mailbox regions; helper macros `er32`, `ew32`, `array_er32`, `array_ew32`, `e1e_flush`.
- Dependencies/integration role: foundational low-level interface used across the VF driver and mailbox code.
- Risks/study notes: queue register macros switch address layouts after queue 3; access macros assume a local `hw` pointer in scope, so misuse is easy outside the established style.
