# Research: sources/bpf-next/drivers/net/ethernet/amd/ariadne.c

Source group: `group-002386-a482205d3fbf`
Grouped report: `Docs/researches/groups/group-002386-a482205d3fbf_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/ariadne.c`
Purpose/integration: Amiga Zorro-II Ariadne driver for the Am79C960/PCnet-ISA, with shared on-board RAM rings, custom word-copy helper `memcpyw()`, open/close/interrupt/TX/RX paths, and Zorro probe/remove plumbing. It depends on `ariadne.h` for already-byte-swapped register constants and descriptor formats.
Risks/study notes: The driver assumes a mostly UP/legacy environment and uses minimal synchronization; multicast changes fully stop/reinit the chip, and non-promiscuous multicast filtering is intentionally coarse. `ariadne_open()` starts the queue before `request_irq()`, so an IRQ-request failure leaves partial open-state setup visible.
