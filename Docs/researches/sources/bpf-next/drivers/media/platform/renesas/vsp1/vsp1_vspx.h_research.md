# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_vspx.h

Source group: `group-002205-5f6a8d1c40e7`
Grouped report: `Docs/researches/groups/group-002205-5f6a8d1c40e7_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_vspx.h`
Tiny header exposing VSPX init/cleanup to the rest of the VSP1 driver. It signals that VSPX is internally managed and not a large standalone surface in this subset; the detailed API lives instead in exported symbols from `vsp1_vspx.c`.
