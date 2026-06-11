# Research: sources/bpf-next/drivers/block/ps3disk.c

Source group: `group-001067-01978c2285fa`
Grouped report: `Docs/researches/groups/group-001067-01978c2285fa_research.md`

## `sources/bpf-next/drivers/block/ps3disk.c`
- Purpose: PS3 disk block driver that exposes PS3 storage regions as Linux block devices using LV1 hypervisor storage calls.
- Important symbols: `struct ps3disk_private` holds the queue lock, blk-mq tag set, single in-flight request pointer, geometry info, and ATA model/capacity. `ps3disk_submit_request_sg()` uses a bounce buffer plus `lv1_storage_read()/write()`. `ps3disk_identify()` issues an ATA IDENTIFY command and parses capacity/model.
- Dependencies/configuration: depends on PS3 firmware/HV interfaces (`lv1call.h`, `ps3stor.h`, `firmware.h`), blk-mq, and ATA helpers. Queue limits are derived from `dev->blk_size` and fixed `BOUNCE_SIZE` (`64 KiB`).
- Integration role: registered as a `ps3_system_bus_driver` for `PS3_MATCH_ID_STOR_DISK`; probe allocates the bounce buffer, sets up PS3 storage interrupt handling, creates a single-queue blk-mq disk, and publishes it under names like `ps3da`.
- Risks: request handling is effectively single outstanding I/O via `priv->req`; interrupt completion assumes the stored request is authoritative. `ps3disk_identify(dev)` is called without checking its return value, so probe can continue with missing model/raw-capacity metadata. All data transfers are capped by the bounce buffer and block-size alignment constraints.
- Study notes: the main flow is `ps3disk_queue_rq()` -> `ps3disk_do_request()` -> async LV1 request -> `ps3disk_interrupt()` completion. The scatter/gather helpers only marshal between bios and the bounce buffer; actual DMA is hypervisor-managed.
