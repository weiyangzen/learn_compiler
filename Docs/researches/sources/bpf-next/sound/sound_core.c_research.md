# Research: sources/bpf-next/sound/sound_core.c

Source group: `group-004401-5b016fbaa2fb`
Grouped report: `Docs/researches/groups/group-004401-5b016fbaa2fb_research.md`

## `sources/bpf-next/sound/sound_core.c`
- Purpose: common Linux sound class registration plus legacy OSS soundcore compatibility layer when `CONFIG_SOUND_OSS_CORE` is enabled.
- Important symbols: `sound_class` creates `/dev/snd/*` devnodes except for legacy `SOUND_MAJOR`; OSS path manages `struct sound_unit` chains, `register_sound_*` helpers, and `soundcore_open()` which can request legacy and standard module aliases.
- Dependencies/integration: exports `sound_class` and OSS registration helpers used by old sound drivers/compat layers; initialization is via `subsys_initcall`.
- Risks: OSS support maintains linked lists under a spinlock and has legacy preclaim behavior controlled by `preclaim_oss`; manual minor allocation and alias request sequencing are compatibility baggage.
- Study notes: the file is split cleanly: ALSA/common class support at top, OSS emulation/dispatch below the `#ifdef`.
