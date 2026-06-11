# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-scb.c

Source group: `group-002159-5a9141f4f708`
Grouped report: `Docs/researches/groups/group-002159-5a9141f4f708_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-scb.c`
- Purpose: initializes the System Control Block area shared with cx18 firmware.
- Important symbols: `cx18_init_scb()` zeros the reserved SCB region, writes all inter-processor IRQ and ACK bitmasks, stores mailbox offsets using `offsetof(struct cx18_scb, ...)`, sets `ipc_offset`, and marks `epu_state` ready.
- Dependencies: uses MMIO helpers `cx18_setup_page`, `cx18_memset_io`, `cx18_writel`; depends on the exact `struct cx18_scb` layout and IRQ constants from `cx18-scb.h`.
- Integration role: establishes the firmware-visible ABI for mailbox locations and interrupt routing before higher-level capture/queue code starts using `cx->scb`.
- Risks: this code is layout-sensitive. Any `struct cx18_scb` change without matching firmware expectations breaks mailbox discovery and IRQ handshakes.
- Study notes: the repeated writes are not boilerplate; they encode the CPU/APU/HPU/PPU/EPU communication matrix and are effectively firmware contract data.
