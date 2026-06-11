# Research: sources/bpf-next/drivers/gpu/drm/xe/instructions/xe_gfxpipe_commands.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/instructions/xe_gfxpipe_commands.h`
Large table of graphics pipeline command encodings, split across common, single-DW, compute, and 3D pipelines. Important symbols are `GFXPIPE_*` field masks, `*_CMD()` constructors, and the many named packet opcodes such as `PIPELINE_SELECT`, `STATE_BASE_ADDRESS`, and `CMD_3DSTATE_*`; it depends on `xe_instr_defs.h`. Integration role is batch-buffer assembly for render/compute/display-adjacent GPU programming; study notes: this is data-heavy and correctness depends on exact opcode/subopcode values, so cross-check packet length/field rules in users.
