# Research: sources/bpf-next/sound/soc/rockchip/rockchip_max98090.c

Source group: `group-004381-d56ed836ea77`
Grouped report: `Docs/researches/groups/group-004381-d56ed836ea77_research.md`

## `sources/bpf-next/sound/soc/rockchip/rockchip_max98090.c`
- Purpose: Rockchip machine driver variants for boards using MAX98090 analog audio, HDMI audio, or both, plus optional TS3A227E headset detection.
- Important symbols: Three static `snd_soc_card` definitions select analog-only, HDMI-only, or combined topologies; `rk_aif1_hw_params()` sets CPU/codec sysclks by sample-rate family; `rk_98090_headset_init()` enables headset jack/button detection through `ts3a227e_enable_jack_detect()`.
- Dependencies/integration: Parses DT phandles `rockchip,i2s-controller`, `rockchip,audio-codec`, `rockchip,hdmi-codec`, optional `rockchip,headset-codec`, and card name `rockchip,model`.
- Integration role: Machine layer only; relies on Rockchip I2S CPU DAI and external codec drivers, and registers HDMI jack if HDMI codec is present.
- Risks/study notes: Many globals (`headset_jack`, cards, dailinks, aux dev) are mutable and shared; `rk_aif1_startup()` forces period size exactly 240 due to PL330 stress-testing issues, which is a notable platform constraint.
