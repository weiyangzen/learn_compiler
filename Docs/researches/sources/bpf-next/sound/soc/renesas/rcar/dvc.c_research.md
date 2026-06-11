# Research: sources/bpf-next/sound/soc/renesas/rcar/dvc.c

Source group: `group-004380-aeb4cb305e74`
Grouped report: `Docs/researches/groups/group-004380-aeb4cb305e74_research.md`

## `sources/bpf-next/sound/soc/renesas/rcar/dvc.c`
- Purpose: Digital Volume Control block for per-channel volume, mute, and ramping on playback/capture streams; sits behind CMD in the SCU chain.
- Important symbols/config: `struct rsnd_dvc` keeps kcontrol state for volume/mute/ramp; `rsnd_dvc_volume_init()` programs `DVC_ADINR`, `DVUCR`, ramp registers, and initial per-channel volume; `rsnd_dvc_volume_update()` applies live kcontrol changes through `DVC_DVUER`; PCM controls are named directionally (`DVC Out/In ...`).
- Dependencies/integration/risks: depends on core kcontrol helpers, CMD attachment, DMA channel lookup via `rsnd_dvc_dma_req()`, and DALIGN/channel helpers from `core.c`. Risk: ramp mode uses a scaled-down approximation (`VRDBR` derived from 24-bit volume), so user-visible ramp behavior is tightly hardware-specific and not obviously linear.
