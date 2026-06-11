# Research: sources/bpf-next/sound/soc/rockchip/rk3288_hdmi_analog.c

Source group: `group-004381-d56ed836ea77`
Grouped report: `Docs/researches/groups/group-004381-d56ed836ea77_research.md`

## `sources/bpf-next/sound/soc/rockchip/rk3288_hdmi_analog.c`
- Purpose: RK3288 machine driver combining one external analog codec and one HDMI audio codec on a single CPU I2S controller.
- Important symbols: `rk_hw_params()` selects MCLK families (12.288/24.576/11.2896 MHz) by sample rate and programs both CPU and codec sysclks; `rk_init()` optionally enables headphone jack GPIO detection; DAPM widgets expose `"Analog"` and `"HDMI"`.
- Dependencies/integration: Parses DT properties `rockchip,model`, `rockchip,audio-codec`, `rockchip,i2s-controller`, optional `rockchip,hp-det-gpios`, `rockchip,hp-en`, and routing.
- Integration role: Fills `rk_dailink` with runtime-resolved codec DAI name via `snd_soc_get_dai_name()` and registers the `snd_soc_card`.
- Risks/study notes: Uses global static card/dailink/jack objects, so multiple instances would share mutable state; jack GPIO setup ignores return values from `snd_soc_card_jack_new_pins()`/`snd_soc_jack_add_gpios()`.
