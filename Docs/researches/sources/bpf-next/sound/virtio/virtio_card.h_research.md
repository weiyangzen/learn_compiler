# Research: sources/bpf-next/sound/virtio/virtio_card.h

Source group: `group-004411-80121bb38245`
Grouped report: `Docs/researches/groups/group-004411-80121bb38245_research.md`

## `sources/bpf-next/sound/virtio/virtio_card.h`
- Purpose: shared core declarations for the VirtIO sound driver.
- Important symbols/configuration: `struct virtio_snd_queue`, `struct virtio_kctl`, `struct virtio_snd`, driver/card naming macros, queue accessor inlines, and parse/build/event function prototypes.
- Dependencies/integration: included by all visible VirtIO sound source files; `struct virtio_snd` owns the card, queues, event buffers, discovered topology, and optional controls.
- Risks/study notes: most topology arrays are unprotected plain pointers/counts after init, so runtime mutation is expected to be limited; queue locking is explicitly per-virtqueue, not global.
