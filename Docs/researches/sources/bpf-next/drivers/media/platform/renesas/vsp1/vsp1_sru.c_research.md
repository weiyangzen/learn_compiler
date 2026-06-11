# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_sru.c

Source group: `group-002205-5f6a8d1c40e7`
Grouped report: `Docs/researches/groups/group-002205-5f6a8d1c40e7_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_sru.c`
Implements the Super Resolution Unit: private intensity control, sink/source format negotiation with optional 2x upscale, stream register programming from a six-entry parameter table, and partition metadata updates. It depends on generic entity/subdev helpers and `vsp1_pipe`; the main study point is that scaling policy is heuristic (`output_area > input_area * 9 / 4` triggers 2x) and partition width caps are specialized for overlap support, so SRU behavior is more policy-driven than pure format clamping.
