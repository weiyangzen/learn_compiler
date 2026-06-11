# Research: sources/bpf-next/sound/hda/common/hda_auto_parser.h

Source group: `group-004225-1708fd4c377c`
Grouped report: `Docs/researches/groups/group-004225-1708fd4c377c_research.md`

## `sources/bpf-next/sound/hda/common/hda_auto_parser.h`
Header for BIOS/default-pin auto-configuration parsing helpers.

Important symbols:
- Defines input/output pin categories (`AUTO_PIN_MIC`, `AUTO_PIN_LINE_OUT`, etc.), output/input count limits, and `struct auto_pin_cfg_item`.
- `struct auto_pin_cfg` collects discovered analog/digital outputs, inputs, mono out, and digital type metadata.
- `snd_hda_parse_pin_defcfg()` is the main parser entry point; behavior flags include `HDA_PINCFG_NO_HP_FIXUP`, `HDA_PINCFG_NO_LO_FIXUP`, `HDA_PINCFG_HEADSET_MIC`, and `HDA_PINCFG_HEADPHONE_MIC`.
- Inline accessors like `auto_cfg_hp_outs()` and `auto_cfg_speaker_pins()` normalize cases where the primary line-out type doubles as HP/speaker out.

Dependencies and integration:
- Depends on `hda_local.h` types and macros.
- Consumed by jack/control/parser code, visible here via label helpers and `struct auto_pin_cfg` references in `jack.c`.

Risks and study notes:
- This file is API-only in the provided subset; parser implementation is elsewhere, so semantics should be inferred only from declared fields/flags.
- Fixed array sizes (`AUTO_CFG_MAX_INS`, `AUTO_CFG_MAX_OUTS`) are parser contract limits worth checking in implementation.
