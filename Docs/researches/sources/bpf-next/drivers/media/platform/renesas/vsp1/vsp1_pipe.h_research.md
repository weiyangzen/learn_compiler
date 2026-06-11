# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_pipe.h

Source group: `group-002205-5f6a8d1c40e7`
Grouped report: `Docs/researches/groups/group-002205-5f6a8d1c40e7_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_pipe.h`
Public pipeline header for the VSP1 block: it defines `struct vsp1_format_info`, `enum vsp1_pipeline_state`, `struct vsp1_partition`, and `struct vsp1_pipeline`, plus the exported format/pipeline helpers used by RPF/WPF/video/VSPX code. The important study point is the pipeline object shape: readiness is tracked by a bitmask, entity order is semantically significant for partition propagation, and cached `stream_config` plus `part_table` are the main cross-frame configuration assets.
