# Research: sources/bpf-next/sound/virtio/virtio_pcm_msg.c

Source group: `group-004412-36d466d05757`
Grouped report: `Docs/researches/groups/group-004412-36d466d05757_research.md`

## `sources/bpf-next/sound/virtio/virtio_pcm_msg.c`
- Purpose: allocates per-period virtqueue I/O messages, builds scatterlists for vmalloc-backed PCM buffers, queues messages, and handles completion callbacks.
- Important symbols/configuration: private `struct virtio_pcm_msg`; `virtsnd_pcm_sg_num()`, `virtsnd_pcm_sg_from()`, `virtsnd_pcm_msg_alloc/free/send()`, `virtsnd_pcm_notify_cb()`, `virtsnd_pcm_ctl_msg_alloc()`.
- Dependencies: ALSA runtime buffer layout, virtqueue APIs, vmalloc/page translation helpers, virtio-snd request/status structs, queue accessors from `virtio_card.h`.
- Integration role: this is the data-plane transport. `msg_alloc()` slices the ALSA buffer into one message per period; `msg_send()` accumulates writes until a full period is ready; notify callbacks retire completed messages and schedule ALSA period handling.
- Risks: `msg_alloc()` can return `-ENOMEM` after partially allocating messages and does not self-clean on failure; callers must free later. `msg->length` accumulation assumes writes arrive in-order per message. Completion updates `runtime->delay` from backend latency bytes without extra validation beyond message size handling.
- Study notes: capture vs playback differs only in SG direction counts and how completion size affects `hw_ptr`; that distinction drives most conditionals here.
