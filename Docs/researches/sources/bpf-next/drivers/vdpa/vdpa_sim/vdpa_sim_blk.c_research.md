# Research: sources/bpf-next/drivers/vdpa/vdpa_sim/vdpa_sim_blk.c

Source group: `group-003468-79d1d92fb93e`
Grouped report: `Docs/researches/groups/group-003468-79d1d92fb93e_research.md`

## `sources/bpf-next/drivers/vdpa/vdpa_sim/vdpa_sim_blk.c`
Purpose: block-device frontend for the simulator. It registers a vDPA management device for `VIRTIO_ID_BLOCK`, creates simulated block devices, and implements request execution against an in-memory backend.

Important symbols/configuration: `VDPASIM_BLK_FEATURES` advertises flush/size/seg/topology/MQ/discard/write-zeroes; `vdpasim_blk_handle_req()` parses virtio-blk requests via `vringh`; `shared_backend` module param optionally shares one storage buffer across devices; `vdpasim_blk_get_config()` populates `virtio_blk_config`.

Dependencies/integration: builds on `vdpasim_create()` from the core and registers via `_vdpa_register_device()`. The live request path uses `vringh_*_iotlb()` helpers and virtio-blk UAPI structs.

Risks: `vdpasim_blk_check_range()` logs when `start_sector > capacity` but only returns false on later checks; backend is volatile RAM only; request handling is synchronous in the worker and bounded to reschedule after a few requests; shared backend is globally serialized with `shared_buffer_mutex`.

Study notes: the request engine is a useful worked example of how a software vDPA backend consumes descriptors and completes used entries via `vringh_complete_iotlb()`.
