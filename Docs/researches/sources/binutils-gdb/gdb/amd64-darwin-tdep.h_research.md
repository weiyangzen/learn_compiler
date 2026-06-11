# Research: sources/binutils-gdb/gdb/amd64-darwin-tdep.h

Source group: `group-000277-a31ddcd18806`
Grouped report: `Docs/researches/groups/group-000277-a31ddcd18806_research.md`

## `sources/binutils-gdb/gdb/amd64-darwin-tdep.h`
- Purpose: header exposing Darwin x86-64 thread-state register-offset metadata.
- Important symbols: `amd64_darwin_thread_state_reg_offset[]`, `amd64_darwin_thread_state_num_regs`.
- Dependencies: consumed by Darwin-related code that needs register layout knowledge.
- Integration role: shared declaration point for Darwin AMD64 thread-state mapping.
- Risks: none beyond keeping offsets synchronized with Mach thread structures.
- Study notes: the header is data-only; semantics live in the `.c` file.
