# Research: sources/bpf-next/drivers/scsi/virtio_scsi.c

Source group: `group-003283-635b679413ef`
Grouped report: `Docs/researches/groups/group-003283-635b679413ef_research.md`

## `sources/bpf-next/drivers/scsi/virtio_scsi.c`
Purpose: Linux virtio SCSI host driver implementing request submission, event handling, error handling, queue mapping, and device lifecycle for a virtio-backed SCSI HBA.

Important symbols/configuration:
- Core state: `struct virtio_scsi`, `struct virtio_scsi_vq`, `struct virtio_scsi_cmd`, event work wrapper `virtio_scsi_event_node`.
- Queue completion path: `virtscsi_vq_done()`, `virtscsi_req_done()`, `virtscsi_complete_cmd()`.
- Submission path: `__virtscsi_add_cmd()`, `virtscsi_add_cmd()`, `virtio_scsi_init_hdr[_pi]()`, `virtscsi_queuecommand()`.
- Error handling: `virtscsi_tmf()`, `virtscsi_abort()`, `virtscsi_device_reset()`, timeout policy `virtscsi_eh_timed_out()`.
- Event/hotplug handling: `virtscsi_handle_event()`, `virtscsi_handle_transport_reset()`, `virtscsi_handle_param_change()`, `virtscsi_rescan_hotunplug()`.
- Init/probe/remove: `virtscsi_init()`, `virtscsi_probe()`, `virtscsi_remove()`, PM `freeze/restore`.
- Module-global tunable: `virtscsi_poll_queues`.

Dependencies:
- Virtio core (`virtqueue_*`, `virtio_find_vqs`, config reads/writes).
- SCSI midlayer (`scsi_host_alloc`, `scsi_done`, queue depth, scan/add/remove device, integrity support).
- Block MQ and optional T10 PI support.

Integration role:
- Bridges SCSI commands to virtio request/control/event virtqueues.
- Exposes a `scsi_host_template` with blk-mq polling, queue mapping, and task-management operations.
- Uses module init to create a slab cache and mempool for TMF/control commands.

Risks:
- Queueing/completion rely on correct scatterlist ordering, especially with protection information SGs.
- Event processing mixes IRQ context completion with deferred work and resubmission of event buffers; shutdown correctness depends on `stop_events` and `cancel_work_sync`.
- `virtqueue_get_buf` completion handling assumes the host always returns responses matching issued commands.
- Poll queue count is runtime configurable; queue topology and CPU mapping depend on both host config and module parameter.

Study notes:
- The critical flow is `queuecommand -> virtqueue -> req_done -> complete_cmd`.
- Read `virtscsi_probe()` together with `virtscsi_init()` to understand how queue counts, `nr_maps`, and host limits are derived from device config.
- Error recovery is spec-driven TMF plus an explicit one-shot poll of request queues.
