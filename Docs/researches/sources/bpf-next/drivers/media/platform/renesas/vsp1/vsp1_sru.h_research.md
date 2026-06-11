# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_sru.h

Source group: `group-002205-5f6a8d1c40e7`
Grouped report: `Docs/researches/groups/group-002205-5f6a8d1c40e7_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_sru.h`
Minimal SRU interface header defining pad indices, `struct vsp1_sru`, and the create helper. Its main value is showing that SRU state is intentionally tiny in this layer: nearly all behavior comes from generic `vsp1_entity` state plus the single `intensity` knob.
