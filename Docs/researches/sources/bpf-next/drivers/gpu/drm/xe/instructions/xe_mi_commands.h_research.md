# Research: sources/bpf-next/drivers/gpu/drm/xe/instructions/xe_mi_commands.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/instructions/xe_mi_commands.h`
Defines the MI command encoding set used across GT engines. Important symbols include core packets like `MI_NOOP`, `MI_BATCH_BUFFER_START/END`, `MI_LOAD_REGISTER_IMM`, `MI_STORE_DATA_IMM`, `MI_FLUSH_DW`, semaphore wait forms, and their field helpers; it depends on `xe_instr_defs.h`. Integration role is foundational batch programming for synchronization, register access, and control flow; study notes: several helpers encode instruction length indirectly, and there are both older/newer semaphore variants that callers must select appropriately.
