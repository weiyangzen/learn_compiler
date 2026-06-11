# Research: sources/bpf-next/fs/jffs2/debug.h

Source group: `group-003597-4674ec960ab9`
Grouped report: `Docs/researches/groups/group-003597-4674ec960ab9_research.md`

## `sources/bpf-next/fs/jffs2/debug.h`
- Purpose: debug configuration header and macro façade for diagnostics, dumps, and integrity checks.
- Important symbols/config: `CONFIG_JFFS2_FS_DEBUG` levels, per-subsystem debug-enable macros, `jffs2_dbg(level, ...)`, severity wrappers (`JFFS2_ERROR`, `JFFS2_WARNING`, etc.), and wrapper macros that compile checks/dumps in or out.
- Dependencies: kernel logging, current task PID reporting, and declarations implemented in `debug.c`.
- Integration role: all other JFFS2 files include this indirectly via `nodelist.h` and use the macros without paying cost when debug is disabled.
- Risks: the `jffs2_dbg_dump_buffer` macro expands to `__jffs2_dbg_dump_buffer(*buf, len, offs)`, which looks type-incorrect and suspicious in the enabled-debug path; many wrappers are statement-like macros with semicolon quirks.
- Study notes: “sanity” checks are always enabled in this header, while more expensive paranoia/dump paths depend on debug level.
