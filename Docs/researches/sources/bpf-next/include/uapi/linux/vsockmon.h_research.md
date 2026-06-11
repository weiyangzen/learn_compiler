# Research: sources/bpf-next/include/uapi/linux/vsockmon.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/vsockmon.h`
Purpose: capture-format header for vsock packet monitoring. Important pieces are `struct af_vsockmon_hdr`, op enum (`CONNECT`, `DISCONNECT`, `CONTROL`, `PAYLOAD`), and transport enum currently naming virtio transport with `struct virtio_vsock_hdr`. Depends on `linux/virtio_vsock.h`; integration role is pcap-like decoding boundary for AF_VSOCK traffic. Risk/study note: header intentionally duplicates some transport information; consumers must use `len`/`transport` before parsing transport-specific bytes.
