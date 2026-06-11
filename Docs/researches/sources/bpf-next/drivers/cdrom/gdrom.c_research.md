# Research: sources/bpf-next/drivers/cdrom/gdrom.c

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/cdrom/gdrom.c`
- Purpose: SEGA Dreamcast GD-ROM block/CD-ROM driver. It exposes one platform-backed optical device through both the block layer (`gendisk`, `blk-mq`) and the generic CD-ROM layer (`cdrom_device_info`).
- Important symbols: hardware register macros at `0xA05F7000+`, command opcodes (`GDROM_COM_*`), global singleton `gd`, TOC container `struct gdromtoc`, identify payload `struct gdrom_id`, IRQ handlers `gdrom_command_interrupt()` / `gdrom_dma_interrupt()`, DMA read path `gdrom_readdisk_dma()`, probe/remove `probe_gdrom()` / `remove_gdrom()`.
- Dependencies: SH/Dreamcast-specific headers (`mach/dma.h`, `mach/sysasic.h`, raw MMIO), Linux block/CD-ROM APIs, platform bus, request IRQs `HW_EVENT_GDROM_CMD` and `HW_EVENT_GDROM_DMA`.
- Integration role: low-level command helpers issue ATA-like packet commands over MMIO; probe registers a block major, CD-ROM ops, blk-mq queue, DMA mode, and a synthetic platform device/driver pair via `init_gdrom()`.
- Risks: nearly all device state is global/singleton; request path assumes one-segment contiguous DMA (`max_segments = 1`, direct `bio_page(req->bio)`); many waits are busy-spins with minimal recovery; error handling mixes `gd.pending` / `gd.transfer` flags and shared waitqueues; some cleanup ordering is fragile (`put_disk` without obvious `blk_cleanup_disk`, limited lifetime management).
- Study notes: follow control flow from `probe_gdrom()` to `gdrom_init_dma_mode()` to `gdrom_queue_rq()`; packet-command flow is `gdrom_packetcommand()` -> `gdrom_spicommand()` -> interrupt completion -> waitqueue wakeup.
