# Research: sources/bpf-next/sound/soc/mediatek/mt8189/Makefile

Source group: `group-004369-ad4dca61284f`
Grouped report: `Docs/researches/groups/group-004369-ad4dca61284f_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8189/Makefile`
Purpose: kernel build wiring for the MT8189 ASoC drivers.

- Important symbols/config:
  - Adds common include path with `subdir-ccflags-y += -I$(srctree)/sound/soc/mediatek/common`.
  - Aggregates platform-driver objects into `snd-soc-mt8189-afe-objs`.
  - Exposes two config-controlled modules: `CONFIG_SND_SOC_MT8189` for the AFE platform driver and `CONFIG_SND_SOC_MT8189_NAU8825` for the machine driver.
- Dependencies:
  - Kernel kbuild object aggregation and the shared MediaTek common headers under `sound/soc/mediatek/common`.
- Integration role:
  - Defines the compilation unit boundaries: clock control (`mt8189-afe-clk.o`) is part of the core AFE object, not a separate module.
  - Shows current platform scope: ADDA, I2S, PCM, and TDM DAIs are included; only one visible machine driver target here is `mt8189-nau8825.o`.
- Risks:
  - Build composition is manual; missing an object here silently drops functionality at link time.
  - The common include path is broad and can hide include coupling across Mediatek subtrees.
- Study notes:
  - This is the quickest index of the MT8189 driver surface present in-tree.
