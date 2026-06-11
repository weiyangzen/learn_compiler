# Research: sources/bpf-next/drivers/media/pci/b2c2/flexcop-pci.c

Source group: `group-002155-49d3cd7dca29`
Grouped report: `Docs/researches/groups/group-002155-49d3cd7dca29_research.md`

## `sources/bpf-next/drivers/media/pci/b2c2/flexcop-pci.c`
- Purpose: PCI transport driver for FlexCopII/III cards, covering BAR mapping, IRQ setup, DMA setup, stream start/stop, and watchdog-based recovery.
- Important symbols/configuration: module params `enable_pid_filtering`, `irq_chk_intv`, `debug`; `struct flexcop_pci` stores BAR, two DMA channels, DMA1 cursor tracking, delayed watchdog work, and `flexcop_device *fc_dev`.
- Dependencies: `flexcop-common.h`, DMA helpers from `flexcop-dma.c`, higher-level core hooks such as `flexcop_device_initialize`, `flexcop_pid_feed_control`, `flexcop_pass_dmx_packets`, `flexcop_pass_dmx_data`, `flexcop_sram_set_dest`, and Linux PCI/workqueue/IRQ APIs.
- Integration role: binds PCI IDs, wires bus-specific callbacks into `struct flexcop_device`, configures DMA1 for demux streaming and DMA2 for CA/network SRAM targets, and translates hardware IRQs into demux packet/data submission.
- Risks: ISR has two modes with different assumptions: page-change IRQ sends whole 188-byte packet counts, timer IRQ sends arbitrary byte spans and must track wraparound correctly; `error:` path in ISR just unlocks and returns current `ret`, so invalid `cur_pos` silently drops handling; watchdog resets PID filters after three stalled checks, which is a recovery heuristic rather than a proven fix.
- Study notes: PID filtering changes interrupt strategy: with filtering enabled, timer IRQs are preferred for low-latency sparse traffic; teardown ordering is careful (`cancel_delayed_work_sync`, DMA exit, core exit, PCI exit), worth preserving if modifying probe/remove.
