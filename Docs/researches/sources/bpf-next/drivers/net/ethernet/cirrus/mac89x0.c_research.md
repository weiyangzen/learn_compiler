# Research: sources/bpf-next/drivers/net/ethernet/cirrus/mac89x0.c

Source group: `group-002441-33bb8b2ca13a`
Grouped report: `Docs/researches/groups/group-002441-33bb8b2ca13a_research.md`

## `sources/bpf-next/drivers/net/ethernet/cirrus/mac89x0.c`
- Purpose: stripped-down Macintosh/NuBus-specific CS89x0 driver for legacy Dayna/LC-style cards, reusing CS89x0 register definitions but removing most ISA/media-autodetect complexity.
- Important symbols/config: local `struct net_local` keeps only debug/message level, chip identity, RX mode/config, and send command tuning; `readreg_io`/`writereg_io` use NuBus slot I/O space, while `readreg`/`writereg` use shared-memory packet page access via `dev->mem_start`.
- Probe/integration: `mac89x0_device_probe()` hardcodes NuBus slot `0xE`, skips probing if a real NuBus function resource exists, verifies the CS8900 signature at ISA-like offset `DEFAULTIOBASE`, enables shared memory, reads chip revision and EEPROM MAC, derives IRQ via `SLOT2IRQ`, and registers a platform-style netdev.
- Data path: `net_open()` writes MAC/IRQ/setup registers, enables RX/TX/interrupts; `net_send_packet()` writes frame data directly into shared memory packet RAM; `net_interrupt()` drains ISQ events and updates stats; `net_rx()` copies from shared memory receive window into an SKB.
- Dependencies: depends on NuBus accessors (`nubus_readw/writew`), old Mac interrupt helpers, and `cs89x0.h`; no DMA or media-sense paths are present.
- Risks/study notes: probe logic is intentionally platform-specific and “brain-damaged ISA-like”; IRQ protection uses `local_irq_save` rather than fine-grained locking; receive allocation uses `alloc_skb(length, GFP_ATOMIC)` without extra headroom/alignment unlike newer drivers.
