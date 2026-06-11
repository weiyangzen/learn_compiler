# Research: sources/bpf-next/drivers/base/regmap/regmap-ac97.c

Source group: `group-001056-068960ad4726`
Grouped report: `Docs/researches/groups/group-001056-068960ad4726_research.md`

## `sources/bpf-next/drivers/base/regmap/regmap-ac97.c`
- Purpose: AC’97 regmap transport adapter plus default volatile-register policy helper.
- Important symbols: `regmap_ac97_default_volatile()` enumerates volatile AC’97 registers; simple bus ops `regmap_ac97_reg_read()` / `regmap_ac97_reg_write()` delegate to `snd_ac97->bus->ops`; exported constructors `__regmap_init_ac97()` and `__devm_regmap_init_ac97()`.
- Dependencies: ALSA AC’97 core (`struct snd_ac97` and bus ops), generic regmap init helpers, module metadata.
- Integration role: allows AC’97 codec drivers to use regmap API on top of existing AC’97 bus read/write callbacks.
- Risks: bus ops are assumed synchronous and infallible at the callback layer, since wrappers always return `0`; volatile helper only reflects standard AC’97 register semantics and may not cover vendor quirks by itself.
- Study notes: this file is intentionally thin; most behavior comes from generic regmap core once the bus shim is provided.
