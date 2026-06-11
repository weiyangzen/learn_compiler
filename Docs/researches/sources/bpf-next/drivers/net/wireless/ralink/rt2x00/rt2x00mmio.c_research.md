# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00mmio.c

Source group: `group-002852-9f3898eb15a0`
Grouped report: `Docs/researches/groups/group-002852-9f3898eb15a0_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2x00mmio.c`
- Purpose: transport-neutral MMIO support for rt2x00 PCI/SoC-style devices: busy-wait register access, RX completion handling, descriptor DMA allocation, and IRQ registration.
- Important symbols: `rt2x00mmio_regbusy_read()` polls a register field until its busy bit clears. `rt2x00mmio_rxdone()` drains RX entries, attaches descriptor metadata to the skb descriptor, and hands frames to `rt2x00lib_rxdone()`. `rt2x00mmio_initialize()`/`uninitialize()` allocate per-queue coherent descriptor memory and register/free the shared IRQ handler.
- Dependencies: Linux MMIO/DMA/IRQ APIs plus rt2x00 queue and lib callbacks, especially `ops->lib->get_entry_state`, `irq_handler`, `dmastart`, `dmadone`, and `rxdone`.
- Integration role: used by MMIO-backed device drivers such as `rt61pci` as their common low-level transport implementation.
- Risks: `rt2x00mmio_rxdone()` caps one pass at 15 processed frames (`max_rx` starts at 16 and pre-decrements), so heavy RX depends on repeated scheduling by the caller. `rt2x00mmio_flush_queue()` ignores `drop` and only waits, so real flushing semantics depend on higher layers or hardware completion. `regbusy_read()` returns boolean-style `1/0`, not errno-style codes.
- Study notes: coherent descriptor memory is allocated once per queue, then each `queue_entry_priv_mmio` gets a pointer/DMA offset into that block. This layout is what device-specific descriptor writers later consume.
