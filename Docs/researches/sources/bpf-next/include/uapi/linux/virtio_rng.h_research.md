# Research: sources/bpf-next/include/uapi/linux/virtio_rng.h

Source group: `group-003885-f8826b20d7ae`
Grouped report: `Docs/researches/groups/group-003885-f8826b20d7ae_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_rng.h`
Purpose: placeholder UAPI header for virtio RNG devices. It only includes `virtio_ids.h` and `virtio_config.h`, so the integration role is mostly type/ID discovery rather than device-specific structs. Risk/study note: absence of extra ABI here means the device relies on generic virtqueue/config conventions elsewhere.
