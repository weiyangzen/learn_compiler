# Research: sources/bpf-next/include/linux/atmel_pdc.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/atmel_pdc.h`
- Purpose: shared register definitions for Atmel Peripheral Data Controller DMA-like engines.
- Important symbols: register offsets for receive/transmit pointer/count/current-next slots, control/status registers, enable/disable bits, and `ATMEL_PDC_SCND_BUF_OFF`.
- Dependencies/integration: low-level Atmel peripheral drivers use this to program PDC transfers.
- Risks/study notes: purely MMIO constants; semantics depend on peripheral-specific integration. The second-buffer offset constant is useful when code wants generic current/next register stepping.
