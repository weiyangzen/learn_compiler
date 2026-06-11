# Research: sources/bpf-next/sound/soc/rockchip/Makefile

Source group: `group-004381-d56ed836ea77`
Grouped report: `Docs/researches/groups/group-004381-d56ed836ea77_research.md`

## `sources/bpf-next/sound/soc/rockchip/Makefile`
- Purpose: Kernel object wiring for Rockchip ASoC drivers.
- Important symbols/configuration: Maps config symbols to controller objects (`rockchip_i2s.o`, `rockchip_i2s_tdm.o`, `rockchip_pdm.o`, `rockchip_sai.o`, `rockchip_spdif.o`) and machine drivers (`rockchip_max98090.o`, `rockchip_rt5645.o`, `rk3288_hdmi_analog.o`, `rk3399_gru_sound.o`).
- Dependencies/integration: Reflects Kconfig names exactly; indicates each controller builds as a single-object module, not a split core/helpers module.
- Study notes: Presence of `rockchip_sai.o` and `rockchip_spdif.o` in build rules but absence from the prompt means no inference should be made about their implementation.
