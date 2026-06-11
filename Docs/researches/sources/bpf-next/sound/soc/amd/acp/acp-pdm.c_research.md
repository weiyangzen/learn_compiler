# Research: sources/bpf-next/sound/soc/amd/acp/acp-pdm.c

Source group: `group-004263-73ece151ad65`
Grouped report: `Docs/researches/groups/group-004263-73ece151ad65_research.md`

## `sources/bpf-next/sound/soc/amd/acp/acp-pdm.c`
- Purpose: ACP DMIC/PDM DAI operations implementation.
- Important symbols: `acp_dmic_prepare()` programs ring buffer address/size/watermark; `acp_dmic_dai_trigger()` toggles `ACP_WOV_PDM_ENABLE` and polls DMA enable state; `acp_dmic_hwparams()` accepts 2/4/6 channels and only `SNDRV_PCM_FORMAT_S32_LE`; startup tags the stream as `DMIC_INSTANCE`.
- Dependencies/integration: uses `struct acp_stream` in `runtime->private_data`, ACP register macros from `amd.h`/`chip_offset_byte.h`, and exports `acp_dmic_dai_ops` for Renoir/Rembrandt/ACP63/ACP70 DAI tables.
- Risks: visible policy mismatch with `acp-mach-common.c`, where DMIC machine constraints only expose 2 or 4 channels; 6-channel support exists here but may be unreachable through current machine glue.
- Study notes: resume logic elsewhere relies on `DMIC_INSTANCE == 0`; that is why platform resume code tests `if (stream->dai_id) ... else restore_acp_pdm_params()`.
