# Research: sources/bpf-next/include/sound/sof/dai-imx.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/sof/dai-imx.h`
Purpose: NXP i.MX-specific SOF DAI ABI. Important structs are ESAI/SAI configs carrying MCLK/BCLK/FSYNC/TDM parameters and `sof_ipc_dai_micfil_params` for PDM capture; depends on the generic SOF header. Study note: ESAI and SAI layouts are intentionally parallel, which simplifies generic handling but makes it easy to misroute the wrong DAI type if enum selection is wrong.
