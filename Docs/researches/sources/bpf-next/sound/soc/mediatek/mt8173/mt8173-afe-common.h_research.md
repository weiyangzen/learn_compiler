# Research: sources/bpf-next/sound/soc/mediatek/mt8173/mt8173-afe-common.h

Source group: `group-004364-e7a2eb27c9ba`
Grouped report: `Docs/researches/groups/group-004364-e7a2eb27c9ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8173/mt8173-afe-common.h`
Minimal MT8173 common header defining memif IDs, AFE I/O endpoint IDs, IRQ IDs, and clock IDs. It depends only on `linux/clk.h` and `linux/regmap.h` in the visible subset, and likely serves as the enum namespace shared by the unseen platform/machine sources. Integration role is index stability: these enums will be used as array keys and DAI identifiers elsewhere. Study note: with only declarations visible, the main value here is understanding MT8173’s broader hardware surface, including HDMI, modem PCM, PMIC, hardware gain, and merge/BT endpoints.
