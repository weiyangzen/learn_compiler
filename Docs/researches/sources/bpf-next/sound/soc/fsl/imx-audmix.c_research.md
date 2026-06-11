# Research: sources/bpf-next/sound/soc/fsl/imx-audmix.c

Source group: `group-004355-a1fcb52cf25d`
Grouped report: `Docs/researches/groups/group-004355-a1fcb52cf25d_research.md`

## `sources/bpf-next/sound/soc/fsl/imx-audmix.c`
- Purpose: ASoC machine driver that constructs front-end/back-end DPCM links around the NXP AUDMIX block plus SAI endpoints.
- Important symbols: `imx_audmix_fe_startup()`, `imx_audmix_fe_hw_params()`, `imx_audmix_be_hw_params()`, the `name[][3]` table, and `imx_audmix_probe()` dynamic link/route construction.
- Dependencies/integration: uses OF `dais` phandles from the AUDMIX parent, `fsl_audmix.h` limits such as `FSL_AUDMIX_MAX_DAIS` and `FSL_AUDMIX_FORMATS`, and `fsl_sai.h` clock ID `FSL_SAI_CLK_MAST1`.
- Risks/study notes: the probe hardcodes a 3-column naming matrix and expects exactly `FSL_AUDMIX_MAX_DAIS` DT entries; the last parsed DAI is repurposed for capture/output routing, so ordering matters. FE hw_params forces DSP_A, TDM 8x32, and clock direction rules from the datasheet.
