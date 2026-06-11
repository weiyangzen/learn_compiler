# Research: sources/bpf-next/sound/usb/card.h

Source group: `group-004404-d65c3ece7f42`
Grouped report: `Docs/researches/groups/group-004404-d65c3ece7f42_research.md`

## `sources/bpf-next/sound/usb/card.h`
- Purpose: core shared model for USB-audio streaming state across ALSA USB audio code: format descriptions, URB context, endpoint state, substreams, streams, and platform callback hooks.
- Important symbols/configuration: `MAX_NR_RATES`, `MAX_PACKS`, `MAX_PACKS_HS`, `MAX_URBS`, `SYNC_URBS`, `MAX_QUEUE`; `struct audioformat` carries protocol/format/rate/clock/implicit-feedback metadata; `struct snd_usb_endpoint` stores URB rings, packet sizing, sync/frequency tracking, and hw-constraint state; `struct snd_usb_substream` binds ALSA PCM state to data/sync endpoints.
- Dependencies/integration: depends on Linux USB, ALSA PCM/control types, and other local modules (`clock`, `endpoint`, `pcm`) via forward declarations; this header is the central ABI between format parsing, clock management, endpoint transport, and PCM logic.
- Risks/study notes: many fields are concurrency-sensitive (`atomic_t`, `spinlock_t`, list/ring indices); packet sizing fields mix bytes, frames, and Q16.16 rate math, so unit discipline matters when tracing bugs.
