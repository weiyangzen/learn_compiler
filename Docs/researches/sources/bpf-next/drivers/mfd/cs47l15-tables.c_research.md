# Research: sources/bpf-next/drivers/mfd/cs47l15-tables.c

Source group: `group-002286-356903f1fb94`
Grouped report: `Docs/researches/groups/group-002286-356903f1fb94_research.md`

## `sources/bpf-next/drivers/mfd/cs47l15-tables.c`

- Purpose: data/descriptor file for the CS47L15 Madera-family codec, exporting register patches and four regmap configurations for 16-bit vs 32-bit access over SPI or I2C.
- Important symbols/configuration: `cs47l15_patch()` applies `cs47l15_reva_16_patch[]`; `cs47l15_reg_default[]` is the large reset/default register table used by 16-bit regmaps; `cs47l15_is_adsp_memory()` identifies DSP memory windows; `cs47l15_16bit_*` and `cs47l15_32bit_*` readable/volatile callbacks split control-register space from DSP/wavesequencer/OTP space; exported configs differ in `pad_bits`, `val_bits`, `reg_stride`, and max register.
- Dependencies/integration: depends on Madera register definitions and a `struct madera` device carrying `dev` and `regmap`; transport or parent MFD drivers choose the matching exported regmap config based on bus and access width.
- Risks: the switch-heavy readable/volatile filters and large default table are hand-maintained and easy to drift from hardware revisions; selecting the wrong exported regmap config would corrupt framing/stride/endian behavior; the 32-bit configs have no default table, so cache behavior differs from 16-bit mode.
- Study notes: this file is mostly declarative infrastructure; the interesting architectural split is that low register space is treated as 16-bit control space while DSP/sequence regions use separate 32-bit regmaps.
