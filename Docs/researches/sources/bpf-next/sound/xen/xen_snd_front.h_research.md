# Research: sources/bpf-next/sound/xen/xen_snd_front.h

Source group: `group-004412-36d466d05757`
Grouped report: `Docs/researches/groups/group-004412-36d466d05757_research.md`

## `sources/bpf-next/sound/xen/xen_snd_front.h`
- Purpose: top-level frontend driver declarations.
- Important symbols/configuration: `struct xen_snd_front_info` holding XenBus device, card info, event-channel pairs, and parsed config; prototypes for stream RPC helpers.
- Dependencies: `xen_snd_front_cfg.h` and opaque forward declarations for ALSA/event/shared-buffer types.
- Integration role: shared root object passed across config, event-channel, ALSA, and XenBus layers.
- Risks: minimal; mostly glue declarations.
- Study notes: `evt_pairs` count is per stream, not per PCM device.
