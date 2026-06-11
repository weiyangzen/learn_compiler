# Research: sources/bpf-next/sound/soc/codecs/tlv320aic3x.h

Source group: `group-004324-9d05c456af3b`
Grouped report: `Docs/researches/groups/group-004324-9d05c456af3b_research.md`

## `sources/bpf-next/sound/soc/codecs/tlv320aic3x.h`
- Purpose: register map, bitfield constants, model IDs, GPIO/headset enums, and core prototypes for the AIC3x family.
- Important symbols: model IDs `AIC3X_MODEL_*`, all codec register constants, format/power/mute bits, GPIO function enums, `enum aic3x_micbias_voltage`, and exported `aic3x_regmap`/probe/remove prototypes.
- Dependencies/integration: shared by both bus wrappers and the core driver; many control macros directly parameterize `SOC_*` helpers in `tlv320aic3x.c`.
- Risks: some register addresses are variant-overloaded (`CLASSD_CTRL` shares address space with mono path on other parts), so using constants without model checks is unsafe.
- Study notes: the header encodes the public DT-facing feature surface indirectly through enums/macros used in probe/configuration code.
