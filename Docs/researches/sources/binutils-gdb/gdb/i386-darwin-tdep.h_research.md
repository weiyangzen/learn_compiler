# Research: sources/binutils-gdb/gdb/i386-darwin-tdep.h

Source group: `group-000316-3771bd278eed`
Grouped report: `Docs/researches/groups/group-000316-3771bd278eed_research.md`

## `sources/binutils-gdb/gdb/i386-darwin-tdep.h`
- Purpose: header exposing Darwin i386 thread-state register mapping and a DWARF signal-frame predicate.
- Important symbols: `i386_darwin_thread_state_reg_offset[]`, `i386_darwin_thread_state_num_regs`, `darwin_dwarf_signal_frame_p`.
- Dependencies/integration: shared by native Darwin code and tdep code so both use the same thread-state layout constants.
- Risks: none directly; correctness depends on keeping the offset table synchronized with Mach thread-state layout.
- Study notes: small but important interface file for 32-bit Darwin x86 support.
