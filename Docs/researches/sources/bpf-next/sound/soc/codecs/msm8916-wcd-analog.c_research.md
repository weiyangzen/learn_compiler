# Research: sources/bpf-next/sound/soc/codecs/msm8916-wcd-analog.c

Source group: `group-004295-388e85d37dbd`
Grouped report: `Docs/researches/groups/group-004295-388e85d37dbd_research.md`

## `sources/bpf-next/sound/soc/codecs/msm8916-wcd-analog.c`
- Purpose: Qualcomm PM8916 analog codec block driver. It manages analog playback/capture paths, MICBIAS, speaker/ear/headphone power sequences, MBHC headset/button detection, and exposes analog-side DAIs/DAPM controls.
- Important symbols/configuration: `struct pm8916_wcd_analog_priv` carries regulators, jack state, MBHC thresholds, micbias cap modes, and voltage settings parsed from DT. `wcd_reg_defaults_2_0[]` seeds hardware defaults at probe. DAPM event handlers (`pm8916_wcd_analog_enable_adc`, `_enable_spk_pa`, `_enable_ear_pa`, micbias helpers) contain most of the analog bring-up/tear-down sequencing.
- Integration role: This is the analog half of the PM8916 codec. It registers two DAIs (`pdm_rx`, `pdm_tx`) and a large DAPM graph connecting AMIC inputs and analog outputs to the digital codec-side PDM endpoints (`PDM_RX*`, `PDM_TX`). MBHC IRQ handlers report `snd_soc_jack` headset and button events to the system.
- Dependencies: ASoC core/DAPM/jack reporting, regulator bulk APIs, DT properties, platform IRQs, and a regmap supplied by the parent PMIC device.
- Risks: MBHC behavior depends heavily on DT threshold arrays (`qcom,mbhc-vthreshold-low/high`); missing properties silently disable button detection. Button/type detection is stateful (`mbhc_btn0_released`, `detect_accessory_type`) and timing-sensitive. The driver applies many magic delays and literal register values, so regressions are likely if sequencing changes. It writes `CDC_D/A_*` registers directly without local abstractions, which makes subtype/version deltas hard to reason about.
- Study notes: The audio map shows the contract with the digital block clearly: analog outputs consume `PDM_RX1/2/3`, while analog ADCs feed `PDM_TX`. DT parsing is worth reading alongside DAPM events because it materially changes micbias and jack-detect behavior.
