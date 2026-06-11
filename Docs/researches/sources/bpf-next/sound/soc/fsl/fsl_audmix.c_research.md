# Research: sources/bpf-next/sound/soc/fsl/fsl_audmix.c

Source group: `group-004352-527924e877a5`
Grouped report: `Docs/researches/groups/group-004352-527924e877a5_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_audmix.c`
- Purpose: ASoC DAI/component driver for the NXP AUDMIX block, including mixer control kcontrols, DAI format handling, runtime tracking of active TDM inputs, and optional self-registration of an `imx-audmix` platform device.
- Important symbols: `fsl_audmix_state` and `prms[][]` encode legal output-source transitions; `fsl_audmix_put_mix_clk_src()` and `fsl_audmix_put_out_src()` enforce active-TDM constraints; `fsl_audmix_dai_set_fmt()` only accepts `DSP_A` and specific provider/consumer modes; `fsl_audmix_dai_trigger()` updates the active-TDM bitmask.
- Configuration surface: DT compatibles `"fsl,imx8qm-audmix"` and `"fsl,imx952-audmix"`; optional `dais` property triggers registration of an `imx-audmix` platform device for card-level binding.
- Dependencies: `fsl_audmix.h`, regmap, runtime PM, ASoC core. No DMA setup is visible here; this is primarily a control/format block.
- Integration role: exposes three DAIs, two playback inputs and one capture output, plus user controls for mix routing and attenuation. It can operate under an audio-graph card or through the extra platform device path.
- Risks: software state (`priv->tdms`) must reflect real stream activity for control validation to work; output-source transitions depend on a matrix of hardcoded states/messages; capture trigger is intentionally ignored, so only playback activity updates TDM availability.
- Study notes: the control path is more interesting than the DAI path. Read the `prms` table together with `fsl_audmix_state_trans()` to understand mixer routing rules.
