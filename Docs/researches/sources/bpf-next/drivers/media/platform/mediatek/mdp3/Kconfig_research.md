# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp3/Kconfig

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp3/Kconfig`
- Purpose: Kconfig for the newer `mdp3` driver generation.
- Important configuration: `CONFIG_VIDEO_MEDIATEK_MDP3` depends on DMA, remoteproc/SCP, MMSYS, CMDQ, and selects vb2 DMA-contig plus V4L2 mem2mem.
- Dependencies: SCP/CMDQ/MMSYS ecosystem rather than legacy VPU selection.
- Integration role: build-time gate for the newer pipeline-programmed MDP stack.
- Risks: default `n`; substantial firmware/control-plane dependencies are implied by the dependency set.
- Study notes: help text identifies MT8183 origin, but visible code already carries MT8188/MT8195 data.
