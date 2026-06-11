# Research: sources/bpf-next/sound/soc/codecs/msm8916-wcd-digital.c

Source group: `group-004295-388e85d37dbd`
Grouped report: `Docs/researches/groups/group-004295-388e85d37dbd_research.md`

## `sources/bpf-next/sound/soc/codecs/msm8916-wcd-digital.c`
- Purpose: Qualcomm MSM8916 digital codec block driver. It owns LPASS codec MMIO registers, I2S/PDM clocking, RX/TX routing, digital gain/mute/HPF/DC-blocker controls, and programmable IIR filter coefficient access.
- Important symbols/configuration: Large register map for LPASS CDC MMIO. `struct msm8916_wcd_digital_priv` stores `ahbclk` and `mclk`. `WCD_IIR_FILTER_CTL` plus `wcd_iir_filter_ctl` expose five-band coefficient blobs for two IIR engines. DAPM event handlers manage interpolator/decimator resets and DMIC clock selection.
- Integration role: This is the digital half paired with the analog PM8916 codec. It registers playback/capture DAIs (`msm8916_wcd_digital_i2s_rx1`, `...tx1`), routes host-side AIF streams into internal PDM-style signals (`PDM_RX*`, `LPASS_PDM_TX`), and provides DSP-ish controls used by userspace mixers.
- Dependencies: ASoC, MMIO regmap, clocks (`ahbix-clk`, `mclk`), DT-compatible platform binding, and parent wiring to the analog codec via DAPM endpoint names.
- Risks: The IIR coefficient access path is low-level and easy to misuse; it depends on manual address writes and reserved-bit masking. `component_set_sysclk()` only forwards the requested frequency to `clk_set_rate(mclk)` and does not validate the resulting supported rate beyond `startup()`, which only recognizes `12.288 MHz` and `9.6 MHz`. The driver assumes stable naming conventions in DAPM widgets (`DMIC1`/`DMIC2`) and parses the digit from the widget name.
- Study notes: The internal signal model is important: host I2S feeds `RX* MIX` -> interpolators -> `PDM_RX*`; capture goes `ADC/DMIC -> DEC* -> CIC* -> I2S TX*`. The file is a good example of ASoC DAPM being used as a DSP/routing graph, not just analog power control.
