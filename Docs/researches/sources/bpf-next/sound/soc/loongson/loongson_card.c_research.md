# Research: sources/bpf-next/sound/soc/loongson/loongson_card.c

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/loongson/loongson_card.c`
Purpose: generic Loongson machine driver that binds one CPU I2S DAI to a firmware-described codec for either ACPI or DT systems.

Important symbols/configuration: `struct loongson_card_data` with `mclk_fs`; `loongson_card_hw_params()` sets CPU and codec sysclk to `mclk_fs * rate`; parsing paths `loongson_card_parse_acpi()` and `loongson_card_parse_of()` populate `loongson_dai_links[]`. The single link uses `loongson-i2s` and reads `model`, `mclk-fs`, `cpu`, and `codec` properties.

Dependencies/integration: depends on the shared Loongson CPU DAI name, generic ASoC card parsing helpers, ACPI property reference lookup, and OF DAI-link component extraction. This is the board-level piece on top of `loongson_i2s_*`.

Risks/study notes: `codec_name` is a global static buffer, so multi-card scenarios would race or overwrite each other. Probe treats missing `mclk-fs` as fatal rather than optional. ACPI parsing derives codec device name as `i2c-%s`, so firmware naming has to match Linux I2C device naming.
