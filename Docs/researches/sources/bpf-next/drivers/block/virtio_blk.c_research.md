# Research: sources/bpf-next/drivers/block/virtio_blk.c

Source group: `group-001069-badec2ec3b93`
Grouped report: `Docs/researches/groups/group-001069-badec2ec3b93_research.md`

## `sources/bpf-next/drivers/block/virtio_blk.c`
Purpose: virtio block frontend driver that maps Linux block requests onto virtqueues and exposes the resulting disk as a standard `gendisk`.

Important symbols/configuration:
- Device state lives in `struct virtio_blk`; per-virtqueue state in `struct virtio_blk_vq`; per-request PDU in `struct virtblk_req`.
- Module params tune topology and queueing: `num_request_queues`, `poll_queues`, `queue_depth`.
- Request building centers on `virtblk_setup_cmd()`, `virtblk_map_data()`, `virtblk_add_req()`, `virtio_queue_rq()`, and `virtio_queue_rqs()`.
- Completion path is `virtblk_done()` for interrupt-driven queues and `virtblk_poll()` for polling queues.
- Zoned support is optional and handled via `virtblk_read_zoned_limits()`, `virtblk_report_zones()`, and zone-specific request/result handling.

Dependencies:
- Uses virtio config/feature negotiation (`virtio_cread_feature`, `virtqueue_add_sgs`, `virtio_find_vqs`), blk-mq, scatterlists, and optional zoned block support.
- Sysfs exposes `serial` and optionally writable `cache_type` when `VIRTIO_BLK_F_CONFIG_WCE` is negotiated.

Integration role:
- Negotiates host capabilities into `queue_limits` in `virtblk_read_limits()`, allocates blk-mq resources in `virtblk_probe()`, and wires queue maps with `virtblk_map_queues()`.
- Handles both ordinary data I/O and control-ish block commands such as GET_ID, discard/write-zeroes/secure erase, flush, and zone management.
- Resize notifications are asynchronous via `virtblk_config_changed()` and `config_work`.

Risks:
- Correct SG accounting matters: request PDUs inline only a small SG count and spill into chained tables.
- Queue stop/requeue behavior on `virtqueue_add_sgs()` failure distinguishes `-ENOSPC` from `-ENOMEM`; getting this wrong hurts forward progress.
- Zoned devices impose stricter validation, including power-of-two zone size assumptions not mandated by the spec.
- Suspend/reset paths free and recreate virtqueues; ordering with queue freeze/quiesce is important to avoid use-after-free.

Study notes:
- `virtblk_setup_cmd()` is the compact opcode translation table from blk request ops to virtio wire commands.
- `virtblk_read_limits()` is the main feature-to-`queue_limits` translator.
- Compare `virtio_queue_rq()` versus `virtio_queue_rqs()` to see the single-request and batched submission styles.
- `virtblk_request_done()` shows the final translation back from virtio status to blk status and special handling for zone append returned LBA.
