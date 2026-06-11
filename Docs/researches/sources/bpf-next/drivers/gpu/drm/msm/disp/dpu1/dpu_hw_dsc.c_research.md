# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_dsc.c

Source group: `group-001714-946fd1bd6a4b`
Grouped report: `Docs/researches/groups/group-001714-946fd1bd6a4b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_dsc.c`
Implements DSC register programming for one hardware generation, covering enable/disable, picture/slice/rate-control fields, threshold arrays, and optional pingpong binding on newer cores. Important dependencies are `drm_dsc_config`, DRM DSC helper math, and catalog feature bits; risks are dense bit packing and special handling of command mode, 10bpc, and split/multiplex modes where small arithmetic mistakes would program an invalid encoder state.
