# Research: sources/bpf-next/include/sound/sof/dai-mediatek.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/sof/dai-mediatek.h`
Purpose: MediaTek AFE DAI configuration payload for SOF. It exposes one packed struct `sof_ipc_dai_mtk_afe_params` with channel/rate/format/stream ID plus reserved words; depends on SOF header definitions. Integration role is minimal but ABI-sensitive because it sits inside the generic DAI config union.
