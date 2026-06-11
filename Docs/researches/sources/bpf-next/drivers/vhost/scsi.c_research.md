# Research: sources/bpf-next/drivers/vhost/scsi.c

Source group: `group-003473-a6a6bf6f05f7`
Grouped report: `Docs/researches/groups/group-003473-a6a6bf6f05f7_research.md`

## `sources/bpf-next/drivers/vhost/scsi.c`
- Purpose: vhost kernel TCM fabric driver for virtio-scsi initiators, exposing `/dev/vhost-scsi` and binding guest virtqueues to LIO/target-core sessions and configfs-managed target portal groups.
- Important symbols/config:
  - Queue layout enums: control/event/IO VQs; `vhost_scsi_bits[]` exposes `VIRTIO_SCSI_F_HOTPLUG` and `VIRTIO_SCSI_F_T10_PI`.
  - Module params `inline_sg_cnt` and `max_io_vqs` size preallocated scatterlists and number of IO VQs.
  - Core state lives in `struct vhost_scsi`, `struct vhost_scsi_virtqueue`, `struct vhost_scsi_cmd`, `struct vhost_scsi_tmf`, `struct vhost_scsi_tpg`, and `struct vhost_scsi_nexus`.
  - Double inflight slots per VQ (`inflights[2]`, `inflight_idx`) implement flush-safe command tracking.
- Dependencies/integration:
  - Heavy dependency on generic vhost core (`vhost_dev_*`, `vhost_vring_ioctl`, work/poll helpers) plus target core fabric APIs (`target_submit`, `target_submit_tmr`, sessions, TPG/WWN configfs hooks).
  - Uses scatterlist/sg_table mapping, page pinning, and optional copy fallback for misaligned I/O.
  - Exposes both miscdevice ioctls (`VHOST_SCSI_SET_ENDPOINT`, feature/event ioctls, worker ioctls) and configfs fabric operations (`vhost_scsi_ops`).
- Integration role:
  - `vhost_scsi_handle_vq()` parses virtio-scsi command requests, determines direction/protection payload, maps guest iovecs into data/protection SGLs, and submits to target core.
  - Completion is deferred back into vhost worker context via `completion_list` and `vhost_scsi_complete_cmd_work()`, which writes `virtio_scsi_cmd_resp` and signals used buffers.
  - Control queue handles TMF and async-notification commands; event queue injects hotplug/reset events and tracks missed events.
  - Endpoint setup/clear binds a vhost instance to configfs-created TPGs and preallocates per-VQ command resources only after rings are valid.
- Risks/study notes:
  - Lock ordering is explicitly documented: `dev.mutex -> vhost_scsi_mutex -> tpg mutex -> vq mutex`; violations would be easy to introduce.
  - Misaligned data path is performance-sensitive: `vhost_scsi_map_to_sgl()` may reject mappings and fall back to page-copy via `vhost_scsi_copy_iov_to_sgl()`.
  - Resource teardown is intricate: inflight refs, copied pages vs pinned pages, response iovec allocation, TMF delayed response flushing.
  - Backend exposure depends on active nexus/session existence; many `-EIO` cases intentionally translate to guest-visible BAD_TARGET rather than local hard failure.
