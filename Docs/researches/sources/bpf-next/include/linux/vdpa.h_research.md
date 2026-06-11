# Research: sources/bpf-next/include/linux/vdpa.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/vdpa.h`
Purpose: core vDPA framework API for devices, drivers, and management devices. Important symbols: `vdpa_device`, large `vdpa_config_ops`, `vdpa_callback`, virtqueue state structs, registration helpers, `vdpa_driver`, `vdpa_mgmt_dev` and its ops, feature/config/map helpers. Dependencies: device model, virtio, eventfd, vhost IOTLB, net/block virtio config types. Integration role: standardizes how hardware-backed virtio datapaths are exposed to vhost/virtio userspace and parent management drivers. Risks: many callbacks are mandatory despite "optional" wording elsewhere; config access is protected by `cf_lock`; reset/feature ordering is critical and partially encoded in inline wrappers. Study notes: distinguish parent-device management (`vdpa_mgmt_dev`) from actual datapath device (`vdpa_device`), and note `use_va`/`nas`/group-ASID support for advanced DMA translation.
