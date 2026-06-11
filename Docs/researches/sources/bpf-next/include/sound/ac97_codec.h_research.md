# Research: sources/bpf-next/include/sound/ac97_codec.h

Source group: `group-003849-07ee5c21b9c5`
Grouped report: `Docs/researches/groups/group-003849-07ee5c21b9c5_research.md`

## `sources/bpf-next/include/sound/ac97_codec.h`
Primary ALSA AC97 codec/bus interface: vendor-specific register defines, capability/flag bits, `snd_ac97_bus`, `snd_ac97`, `snd_ac97_template`, PCM allocation structures, inline feature predicates, and the exported mixer/reset/rate/power APIs. It depends on ALSA core (`pcm`, `control`, `info`), Linux locking/workqueue/bitops, and `ac97/regs.h`; integration role is to bridge low-level bus ops with codec discovery, mixer/control construction, and PCM slot allocation, with main risks around cached register state, codec quirks, paging/multi-codec synchronization, and config-gated PM/power-save behavior.
