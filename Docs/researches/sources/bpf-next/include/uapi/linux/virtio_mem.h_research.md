# Research: sources/bpf-next/include/uapi/linux/virtio_mem.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_mem.h`
Purpose: virtio-mem device ABI for dynamic memory hotplug-like management. Key pieces are request/response types (`PLUG`, `UNPLUG`, `UNPLUG_ALL`, `STATE`), state/result enums, `struct virtio_mem_req`/`resp`, feature bits, and `struct virtio_mem_config` describing block size, region, usable size, plugged size, and requested size. Dependencies include `virtio_types.h`, `virtio_ids.h`, and `virtio_config.h`; integration role is control-queue protocol plus config-space contract. Risk/study note: this header mixes mutable and immutable config fields and relies on `__virtio*` types, so legacy/native-endian vs modern/little-endian behavior is central.
