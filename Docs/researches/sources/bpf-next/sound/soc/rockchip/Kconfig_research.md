# Research: sources/bpf-next/sound/soc/rockchip/Kconfig

Source group: `group-004381-d56ed836ea77`
Grouped report: `Docs/researches/groups/group-004381-d56ed836ea77_research.md`

## `sources/bpf-next/sound/soc/rockchip/Kconfig`
- Purpose: Build-time menu for Rockchip ASoC controller and machine drivers.
- Important symbols/configuration: Controller configs include `SND_SOC_ROCKCHIP_I2S`, `..._I2S_TDM`, `..._PDM`, `..._SAI`, `..._SPDIF`; board drivers include `..._MAX98090`, `..._RT5645`, `RK3288_HDMI_ANALOG`, `RK3399_GRU_SOUND`.
- Dependencies: Common dependency is `HAVE_CLK`; several machine drivers depend on `I2C`, `GPIOLIB`, `SPI`, or codec-specific symbols and select required codec/controller drivers.
- Integration role: Encodes which modules can be built and auto-selects `SND_SOC_GENERIC_DMAENGINE_PCM` or codec helpers where needed.
- Risks/study notes: This subset shows SAI support is intended but implementation file is not included here; machine-driver selects imply tight coupling to particular codec ecosystems.
