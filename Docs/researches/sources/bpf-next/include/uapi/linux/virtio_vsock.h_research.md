# Research: sources/bpf-next/include/uapi/linux/virtio_vsock.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_vsock.h`
Purpose: virtio-vsock config/event/header ABI. Important symbols are feature `VIRTIO_VSOCK_F_SEQPACKET`, `struct virtio_vsock_config`, transport reset event ID, `struct virtio_vsock_hdr`, socket type/op enums, shutdown flags, and seqpacket end markers. Depends on `types.h`, `virtio_ids.h`, `virtio_config.h`; integration role is the transport packet format for AF_VSOCK over virtio. Risk/study note: all fields are packed little-endian; credit-based flow-control values in the header are ABI-significant.
