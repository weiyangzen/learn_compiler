# Research: sources/bpf-next/sound/usb/6fire/pcm.h

Source group: `group-004403-c68c11c4f780`
Grouped report: `Docs/researches/groups/group-004403-c68c11c4f780_research.md`

## `sources/bpf-next/sound/usb/6fire/pcm.h`
- Purpose: PCM constants and runtime structs for 6Fire.
- Important symbols: `PCM_N_URBS = 16`, `PCM_N_PACKETS_PER_URB = 8`, `PCM_MAX_PACKET_SIZE = 604`; `struct pcm_urb` embeds `struct urb` plus packet descriptors contiguously; `struct pcm_substream` tracks DMA and period offsets; `struct pcm_runtime` owns stream state, URBs, packet sizes, waitqueue, and mutex.
- Dependencies/config: includes ALSA PCM and mutex headers plus `common.h`.
- Integration role: shared layout used by PCM init, handlers, and teardown.
- Risks: comments note sync requirements with other files; any drift breaks firmware/control assumptions.
- Study notes: `rate` stores an index into local tables, not a Hertz value.
