# Research: sources/binutils-gdb/ld/libdep_plugin.c

Source group: `group-000496-d8107d8f61b5`
Grouped report: `Docs/researches/groups/group-000496-d8107d8f61b5_research.md`

## `sources/binutils-gdb/ld/libdep_plugin.c`
- Purpose: sample/specialized linker plugin that reads `__.LIBDEP/ ` members from archives and injects additional `-l`/`-L` dependencies through the plugin API.
- Important symbols: cached transfer-vector hooks (`tv_register_claim_file`, `tv_add_input_library`, `tv_set_extra_library_path`, etc.); `get_libdeps()` scans archive headers manually; `parse_libdep()` tokenizes a dependency line with simple quote handling; registered hooks are `onclaim_file`, `onall_symbols_read`, `oncleanup`.
- Dependencies: linker plugin API (`plugin-api.h`), low-level fd operations (`read`, `lseek`), archive format layout, linker-supplied message and add-library callbacks.
- Integration role: runs as a plugin, not normal linker core. It accumulates dependency records during claim-file callbacks and only adds new libraries/search paths after all symbols are read.
- Risks/study notes: archive parsing is manual and narrow: it looks only for a member with fixed name `__.LIBDEP/ `. `parse_libdep()` only understands quoting/whitespace, not shell escapes. `prevfile` avoids duplicate processing but assumes repeated callbacks are by identical filename.
