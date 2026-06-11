# Research: sources/binutils-gdb/gdb/windows-tdep.h

Source group: `group-000403-a0674f51b788`
Grouped report: `Docs/researches/groups/group-000403-a0674f51b788_research.md`

## `sources/binutils-gdb/gdb/windows-tdep.h`
- Purpose: public declarations for the Windows target-dependent helpers implemented in `windows-tdep.c`.
- Important symbols: exported `init_w32_command_list`, ABI initializers `windows_init_abi`/`cygwin_init_abi`, shared-library/core XML helpers, `windows_core_pid_to_str`, `is_linked_with_cygwin_dll`, and class `cygwin_sigwrapper_frame_unwind`.
- Dependencies/integration: consumers include Windows nat targets, OSABI setup code, and architecture-specific Cygwin unwinders. The unwinder API is expressed via `frame_unwind`.
- Risks: the header exposes pattern-driven unwinder construction, so callers must supply correct architecture-specific instruction patterns.
- Study notes: this file is mostly contract surface; read it with `windows-tdep.c` to understand which helpers are intended for reuse across Windows ports.
