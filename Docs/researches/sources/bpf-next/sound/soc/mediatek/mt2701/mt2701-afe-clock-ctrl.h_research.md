# Research: sources/bpf-next/sound/soc/mediatek/mt2701/mt2701-afe-clock-ctrl.h

Source group: `group-004364-e7a2eb27c9ba`
Grouped report: `Docs/researches/groups/group-004364-e7a2eb27c9ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt2701/mt2701-afe-clock-ctrl.h`
Public prototype header for MT2701 clock-control routines. It exposes AFE-global clock control, per-I2S path enable/disable, mclk control, BT merge clock control, and mclk configuration helpers, with only forward declarations of `struct mtk_base_afe` and `struct mt2701_i2s_path`. Integration role is to decouple clock logic from the main PCM driver while keeping call sites type-stable. Study note: any semantic change in enable/disable sequencing here affects both BE DAI runtime paths and runtime PM callbacks.
