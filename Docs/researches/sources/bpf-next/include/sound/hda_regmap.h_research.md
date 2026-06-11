# Research: sources/bpf-next/include/sound/hda_regmap.h

Source group: `group-003851-8e81d434fb02`
Grouped report: `Docs/researches/groups/group-003851-8e81d434fb02_research.md`

## `sources/bpf-next/include/sound/hda_regmap.h`
- Regmap-based caching/encoding helpers for HD-audio codec verbs and amp controls.
- Important symbols: `snd_hdac_regmap_encode_verb`, `snd_hdac_regmap_encode_amp*`, raw read/write/update entry points, AMP helpers, sync helpers, and `AC_AMP_FAKE_MUTE`.
- Dependencies: Linux regmap, `hdac_device`, verb constants from `hda_verbs.h`.
- Integration role: abstracts verbs as pseudo-registers so codec drivers can cache and sync state instead of issuing every verb directly.
- Risks/study notes: pseudo-register encoding packs NID/verb/control bits into synthetic addresses, so audits must distinguish “real MMIO register” from “cached verb”; lazy caching and uncached reads matter for wakeup/runtime PM correctness.
