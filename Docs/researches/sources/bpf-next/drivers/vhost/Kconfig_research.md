# Research: sources/bpf-next/drivers/vhost/Kconfig

Source group: `group-003472-2bf297310e13`
Grouped report: `Docs/researches/groups/group-003472-2bf297310e13_research.md`

## `sources/bpf-next/drivers/vhost/Kconfig`
Purpose: build configuration for vhost core, helper libraries, and specific backends. Important symbols are `VHOST_IOTLB`, `VHOST_RING`, `VHOST`, and the backend options `VHOST_NET`, `VHOST_SCSI`, `VHOST_VSOCK`, `VHOST_VDPA`; `VHOST_ENABLE_FORK_OWNER_CONTROL` additionally gates two control ioctls and a module parameter. Integration note: `VHOST` and `VHOST_RING` both select `VHOST_IOTLB`, so software IOTLB support is foundational for several vhost pieces.
