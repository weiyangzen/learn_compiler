# Research: sources/bpf-next/drivers/vdpa/vdpa_sim/vdpa_sim.h

Source group: `group-003468-79d1d92fb93e`
Grouped report: `Docs/researches/groups/group-003468-79d1d92fb93e_research.md`

## `sources/bpf-next/drivers/vdpa/vdpa_sim/vdpa_sim.h`
Purpose: public/private header for the simulator core and device-class frontends.

Important symbols/configuration: `VDPASIM_FEATURES` is the baseline transport feature set; `struct vdpasim_virtqueue`, `struct vdpasim_dev_attr`, and `struct vdpasim` define queue state, per-device-class callbacks/capabilities, and simulator runtime state; helper functions convert virtio-endian values based on negotiated `VIRTIO_F_VERSION_1`.

Dependencies/integration: included by the simulator core and both net/block frontends.

Risks/study notes: endian helpers assume either legacy little-endian or modern mode; cross-endian support is explicitly marked TODO.
