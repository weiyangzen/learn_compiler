# Research: sources/bpf-next/sound/virtio/virtio_pcm.h

Source group: `group-004412-36d466d05757`
Grouped report: `Docs/researches/groups/group-004412-36d466d05757_research.md`

## `sources/bpf-next/sound/virtio/virtio_pcm.h`
- Purpose: shared PCM-facing type and API declarations for the virtio-snd driver.
- Important symbols/configuration: `struct virtio_pcm_substream`, `struct virtio_pcm_stream`, `struct virtio_pcm`; external ops table `virtsnd_pcm_ops[]`; control/data message allocation and queueing APIs.
- Dependencies: ALSA PCM types, indirect PCM helper, virtio config types, kernel locking/workqueue/waitqueue primitives.
- Integration role: `virtio_pcm_substream` is the central runtime object, carrying negotiated `hw`, queue state (`msgs`, `msg_count`), pointer state (`hw_ptr`, `buffer_bytes`), and flow-control flags (`xfer_enabled`, `xfer_xrun`, `stopped`, `suspended`).
- Risks: header exposes mutable fields directly, so correctness depends on cross-file locking discipline rather than encapsulation.
- Study notes: pay attention to comments on lock ownership and `msg_count`/`msg_empty`; they explain later stop/flush behavior.
