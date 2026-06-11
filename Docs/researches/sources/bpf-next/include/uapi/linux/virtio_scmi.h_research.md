# Research: sources/bpf-next/include/uapi/linux/virtio_scmi.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_scmi.h`
Purpose: tiny virtio SCMI capability/queue definition header. Important symbols are feature bits `VIRTIO_SCMI_F_P2A_CHANNELS` and `VIRTIO_SCMI_F_SHARED_MEMORY`, plus queue indices `VIRTIO_SCMI_VQ_TX`/`RX`. Depends on `linux/virtio_types.h`; integration role is transport framing for SCMI messages implemented elsewhere. Risk/study note: there is no message struct here, so queue numbering and feature negotiation are the only local ABI.
