# Research: sources/bpf-next/sound/hda/common/auto_parser.c

Source group: `group-004224-8271e444654e`
Grouped report: `Docs/researches/groups/group-004224-8271e444654e_research.md`

## `sources/bpf-next/sound/hda/common/auto_parser.c`
- Purpose: shared BIOS/default-pin parser and fixup infrastructure for HDA codecs. This file is the core of “generic parser + vendor fixups” used by both `sigmatel.c` and `via.c`.
- Important parser flow: `snd_hda_parse_pin_defcfg()` scans all pin widgets, filters invalid/ignored pins, classifies outputs/inputs/digital pins from default config and pin caps, sorts outputs by sequence, applies fallback fixups when line-outs are missing, optionally tags headset/headphone-mic pins, and logs the resulting `auto_pin_cfg`.
- Important helpers: `snd_hda_get_input_pin_attr()`, `hda_get_autocfg_input_label()`, and `snd_hda_get_pin_label()` produce user-facing labels from pin config/location. `reorder_outputs()` converts HDA ordering to ALSA channel ordering.
- Fixup infrastructure: `snd_hda_add_verbs()`, `snd_hda_apply_verbs()`, `snd_hda_apply_pincfgs()`, `snd_hda_apply_fixup()`, and `snd_hda_pick_fixup()` implement the generic fixup mechanism. `__snd_hda_apply_fixup()` handles chained fixups with action-sensitive behavior for pin configs, verbs, functions, and pinctls.
- Dependency role: vendor drivers populate `hda_fixup`/`hda_quirk`/`hda_model_fixup` tables and rely on this file to resolve model strings, PCI/codec SSIDs, pin-matching quirks, and actual application timing.
- Risks/study notes: parser behavior depends on BIOS pin defaults and can be altered by hints like `parser_flags`; small changes here affect many codec drivers. The line-out/HP/speaker fallback logic and headset-mic heuristics are especially cross-cutting and easy sources of behavior drift.
