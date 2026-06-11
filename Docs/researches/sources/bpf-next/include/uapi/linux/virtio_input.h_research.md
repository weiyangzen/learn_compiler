# Research: sources/bpf-next/include/uapi/linux/virtio_input.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_input.h`
Purpose: virtio input device config/event ABI. Important symbols are `enum virtio_input_config_select`, `struct virtio_input_config` with 128-byte union payload, device ID/absinfo structs, and `struct virtio_input_event` for event transport. Depends only on `linux/types.h`; integration role is config-space interpretation plus event queue payload definition. Risk/study note: `select`/`subsel` drive union interpretation, so mismatched size handling or endian conversion on `absinfo`/IDs breaks compatibility.
