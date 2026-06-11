# Research: sources/bpf-next/sound/soc/mediatek/mt8365/mt8365-dai-adda.c

Source group: `group-004374-c83337696490`
Grouped report: `Docs/researches/groups/group-004374-c83337696490_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8365/mt8365-dai-adda.c`
- Purpose: backend DAI implementation for the internal ADDA path on MT8365, covering playback/capture prepare logic, ADDA power refcounting, and simple DAPM exposure.
- Important symbols/configuration: `adda_afe_on_ref_cnt` is a file-global refcount for `AFE_ADDA_UL_DL_CON0` ADDA AFE power. `mt8365_dai_set_adda_out()` programs downlink rate, 8x upsample, mute defaults, gain, and SDM/DC compensation registers; `mt8365_dai_set_adda_in()` programs uplink sampling rate and forces internal ADC selection via `AFE_ADDA_TOP_CON0`.
- Runtime sequencing: startup enables main clock and DAC/DAC_PREDIS or ADC top gates by stream direction. Prepare configures rate/format-dependent registers, enables ADDA out/in, and for playback also enables shared I2S out via helpers from another file. Shutdown disables path-specific blocks, clears prepared state, ungates clocks, and disables main clock.
- DAPM integration: exposes one DAI `"INT ADDA"` plus mixers/switches that tie playback to `O03/O04`, and capture into `"AIN Mux"`. Routes also show hostless FM signal feeding ADDA DL through HW gain.
- Dependencies: uses clock helpers from `mt8365-afe-clk.h`, common private state from `mt8365-afe-common.h`, and generic Mediatek ADDA rate-transform helpers from `mtk-dai-adda-common.h`.
- Integration role: supplies the codec-facing internal analog front-end endpoint used by the main PCM graph.
- Risks: `adda_afe_on_ref_cnt` is global to the module, not per-device. Disable paths again use `~MASK` as the update value, relying on regmap masking semantics. Playback format support is only `S16_LE`, while capture allows `S16_LE|S32_LE`; that asymmetry is intentional here but easy to miss when wiring routes.
- Study notes: this file is mostly about sequencing, not graph complexity. The key cross-file dependency is `mt8365_afe_set_i2s_out*()`, implying ADDA playback leaves the SoC through an I2S-configured digital interface even for the internal analog path setup.
