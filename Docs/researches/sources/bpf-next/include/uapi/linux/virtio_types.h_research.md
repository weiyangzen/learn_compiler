# Research: sources/bpf-next/include/uapi/linux/virtio_types.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_types.h`
Purpose: defines `__virtio16/32/64` as endian-annotated transport types. The main rule is in comments: legacy mode uses native-endian `__u*`, modern virtio uses little-endian `__le*`. Depends on `linux/types.h`; integration role is shared type vocabulary for nearly all virtio UAPI headers. Risk/study note: this abstraction is easy to misuse if code assumes `__virtio*` always means little-endian.
