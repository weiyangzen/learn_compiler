# Research: sources/bpf-next/sound/soc/mediatek/mt2701/mt2701-afe-common.h

Source group: `group-004364-e7a2eb27c9ba`
Grouped report: `Docs/researches/groups/group-004364-e7a2eb27c9ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt2701/mt2701-afe-common.h`
Central MT2701 data model: memif IDs, DAI/I/O IDs, IRQ IDs, base clock IDs, I2S path metadata, SoC variant flags, and the AFE private struct. Important fields include `mt2701_i2s_path.on[]`, `occupied[]`, per-direction `i2s_data[]`, and `struct mt2701_soc_variants { has_one_heart_mode; i2s_num; }`, which drive behavior differences between MT2701 and MT7622-compatible mode. Dependencies include `mt2701-reg.h` for register names and `../common/mtk-base-afe.h` for base framework types. Risk/study note: enum values are used as array indices throughout the driver, so reordering would silently break register tables and DAI numbering.
