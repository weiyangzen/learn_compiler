# Research: sources/bpf-next/sound/soc/codecs/rt1017-sdca-sdw.h

Source group: `group-004303-e50aa9cdefcb`
Grouped report: `Docs/researches/groups/group-004303-e50aa9cdefcb_research.md`

## `sources/bpf-next/sound/soc/codecs/rt1017-sdca-sdw.h`
- Purpose: SDCA/SoundWire-specific header for RT1017 entity IDs, SDCA control IDs, a few register constants, rate encodings, the private struct, and regcache defaults.
- Important symbols/configuration: `FUNC_NUM_SMART_AMP`, SDCA entity/control IDs, `RT1017_CLASSD_INT_1`, `RT1017_PWM_TRIM_1`, PWM source-select masks, sample-rate enum values, and `rt1017_sdca_reg_defaults[]`.
- Integration role: the `.c` file constructs SDCA control-register addresses with `SDW_SDCA_CTL(...)`, uses default cache contents from `rt1017_sdca_reg_defaults[]`, and stores runtime SoundWire state in `struct rt1017_sdca_priv`.
- Dependencies: SoundWire register/type headers, regmap, and ASoC.
- Risks/study notes: the reg default table is part hardware snapshot, part SDCA control-state baseline; because the main driver also performs blind writes, understanding final register state requires reading both files together.
