# Research: sources/bpf-next/include/uapi/linux/virtio_net.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_net.h`
Purpose: very broad virtio-net UAPI covering feature negotiation, config space, RX/TX headers, control virtqueue commands, RSS/hash/offload/notification coalescing, and device statistics. Important symbols include many `VIRTIO_NET_F_*` feature bits, `struct virtio_net_config`, `struct virtio_net_hdr_v1` and legacy header variants, control command classes (`CTRL_RX`, `CTRL_MAC`, `CTRL_MQ`, `CTRL_STATS`, etc.), and stats reply record structs. Dependencies: `types.h`, `virtio_ids.h`, `virtio_config.h`, `virtio_types.h`, `if_ether.h`; integration role is the main guest/device ABI for networking data path and control plane. Risks: heavy legacy compatibility, packed layout, flexible/variable-length payloads, and feature-conditioned struct interpretation make this one of the highest ABI-complexity headers here.
