# Research: sources/bpf-next/drivers/gpu/drm/xe/instructions/xe_gfx_state_commands.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/instructions/xe_gfx_state_commands.h`
Defines the graphics-state command type/opcode layout and the `STATE_WRITE_INLINE` command constant. It depends on `xe_instr_defs.h` and mostly provides a typed wrapper around generic instruction headers. Integration role is shared encoding vocabulary for state packets; low direct risk.
