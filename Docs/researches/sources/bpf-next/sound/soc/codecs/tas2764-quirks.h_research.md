# Research: sources/bpf-next/sound/soc/codecs/tas2764-quirks.h

Source group: `group-004321-683f689c21d5`
Grouped report: `Docs/researches/groups/group-004321-683f689c21d5_research.md`

## `sources/bpf-next/sound/soc/codecs/tas2764-quirks.h`
- Purpose: compile-time quirk catalog for TAS2764, especially Apple-specific register sequences and a special shutdown transition helper.
- Key symbols: quirk bit definitions such as `TAS2764_NOISE_GATE_DISABLE`, static `reg_sequence` arrays, `ENABLED_APPLE_QUIRKS`, `tas2764_do_quirky_pwr_ctrl_change()`, and `tas2764_quirk_init_sequences[]`.
- Dependencies: `regmap_multi_reg_write()`, `snd_soc_component_*` helpers, and `struct tas2764_priv` from `tas2764.c`.
- Integration role: included directly into `tas2764.c`; not a standalone interface.
- Risks: `ENABLED_APPLE_QUIRKS` is a fixed compile-time bitmask in visible code, not board-specific runtime policy. `tas2764_do_quirky_pwr_ctrl_change()` always performs a final `update_bits()` after the shutdown-dance block, which can overwrite an earlier error return and duplicates the power-control write.
- Study notes: this is effectively board/firmware archaeology encoded as register scripts; comments flag several sequences as unknown.
