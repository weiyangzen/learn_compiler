# Research: sources/bpf-next/drivers/vhost/Makefile

Source group: `group-003472-2bf297310e13`
Grouped report: `Docs/researches/groups/group-003472-2bf297310e13_research.md`

## `sources/bpf-next/drivers/vhost/Makefile`
Purpose: object composition for vhost components. It builds standalone backend modules (`vhost_net`, `vhost_scsi`, `vhost_vsock`, `vhost_vdpa`), shared helpers (`vhost_iotlb`, `vringh`), and the core `vhost.o`. Study note: `iotlb.o` is intentionally reusable outside full `CONFIG_VHOST` because `VHOST_IOTLB` and `VHOST_RING` can be selected independently.
