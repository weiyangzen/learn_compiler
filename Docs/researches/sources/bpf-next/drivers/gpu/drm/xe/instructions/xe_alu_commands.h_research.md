# Research: sources/bpf-next/drivers/gpu/drm/xe/instructions/xe_alu_commands.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/instructions/xe_alu_commands.h`
Defines command-streamer ALU instruction encodings and operand selectors. Important symbols are opcode constants, operand constants/macros, `CS_ALU_INSTR()` composition, and convenience builders like `CS_ALU_INSTR_LOAD()`/`STORE()`; it depends on `xe_instr_defs.h` for generic field helpers. Integration role is low-level batch-command construction; risk is entirely bitfield correctness, especially when mixing raw operand values with the convenience macros.
