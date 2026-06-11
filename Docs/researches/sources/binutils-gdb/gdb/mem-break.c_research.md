# Research: sources/binutils-gdb/gdb/mem-break.c

Source group: `group-000328-2ac3932cdb7a`
Grouped report: `Docs/researches/groups/group-000328-2ac3932cdb7a_research.md`

## `sources/binutils-gdb/gdb/mem-break.c`
- Purpose: generic software-breakpoint insertion/removal/validation by patching target memory when no more specialized target support exists.
- Important symbols: `default_memory_insert_breakpoint`, `default_memory_remove_breakpoint`, `memory_insert_breakpoint`, `memory_remove_breakpoint`, `memory_validate_breakpoint`.
- Core logic: insertion fetches architecture-specific breakpoint bytes with `gdbarch_sw_breakpoint_from_kind`, saves original bytes into `bp_target_info::shadow_contents`, sets `shadow_len`, then writes raw memory; removal restores saved bytes; validation rereads memory with breakpoint masking disabled and checks current contents still match the breakpoint opcode.
- Dependencies: breakpoint core (`breakpoint.h`), target memory APIs (`target_read_memory`, `target_write_raw_memory`), architecture hooks (`gdbarch_*breakpoint*`), scoped restore helpers.
- Integration role: default implementation behind target breakpoint ops; the outer wrappers delegate through architecture-specific hooks, allowing per-arch override.
- Risks: insertion ordering around `shadow_len` is subtle and explicitly guards reinsertion/masking interactions; validation only checks opcode bytes, not broader consistency; stack allocation via `alloca` depends on `bplen` being bounded by `BREAKPOINT_MAX`.
- Study notes: distinguish `gdbarch_sw_breakpoint_from_kind` for write/remove from `gdbarch_breakpoint_from_pc` for validation.
