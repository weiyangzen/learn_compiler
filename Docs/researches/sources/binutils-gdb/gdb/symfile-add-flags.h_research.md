# Research: sources/binutils-gdb/gdb/symfile-add-flags.h

Source group: `group-000359-152791521c5f`
Grouped report: `Docs/researches/groups/group-000359-152791521c5f_research.md`

## `sources/binutils-gdb/gdb/symfile-add-flags.h`
- Purpose: isolates `symbol_file_add*` bitflags to avoid circular header dependencies.
- Important symbols/configuration: `enum symfile_add_flag` with `SYMFILE_VERBOSE`, `SYMFILE_MAINLINE`, `SYMFILE_DEFER_BP_RESET`, `SYMFILE_NO_READ`, `SYMFILE_NOT_FILENAME`, `SYMFILE_ALWAYS_CONFIRM`; `DEF_ENUM_FLAGS_TYPE(..., symfile_add_flags)`.
- Dependencies: `gdbsupport/enum-flags.h` for typed bitflag support.
- Integration role: shared control plane for symbol loading behavior across `symfile.c`, separate-debug loading, in-memory symbol loading, and debug wrappers.
- Risks: bit positions start at `1 << 1`, leaving bit 0 unused; callers must consistently combine semantic flags with `objfile_flags`, which are separate.
- Study notes: `SYMFILE_DEFER_BP_RESET` and `SYMFILE_NO_READ` are particularly important because they change global debugger side effects, not just loading verbosity.
