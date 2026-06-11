# Research: sources/bpf-next/sound/virtio/virtio_card.c

Source group: `group-004411-80121bb38245`
Grouped report: `Docs/researches/groups/group-004411-80121bb38245_research.md`

## `sources/bpf-next/sound/virtio/virtio_card.c`
- Purpose: main lifecycle manager for `virtio-snd`: feature validation, virtqueue setup, ALSA card construction, event handling, and PM freeze/restore.
- Important symbols/configuration: module parameter `virtsnd_msg_timeout_ms`, event helpers `virtsnd_event_send()/dispatch()`, `virtsnd_find_vqs()`, `virtsnd_build_devs()`, `virtsnd_probe()/remove()`, and PM hooks.
- Dependencies/integration: central hub calling jack/PCM/chmap/kctl parse/build functions, control message cancellation, and PCM message cleanup; depends on VirtIO feature `VIRTIO_SND_F_CTLS` for dynamic controls.
- Risks/study notes: event callbacks dispatch under the event-queue spinlock, so downstream handlers must be IRQ-safe; teardown assumes ALSA card free happens before substream message cleanup loop ends, which is fine if object ownership matches the rest of the driver.
