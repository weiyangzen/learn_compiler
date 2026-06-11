# Research: sources/binutils-gdb/readline/readline/compat.c

Source group: `group-000586-7776d4c3576d`
Grouped report: `Docs/researches/groups/group-000586-7776d4c3576d_research.md`

## `sources/binutils-gdb/readline/readline/compat.c`
- Purpose: exports legacy function names as thin wrappers around current `rl_*` APIs for backward compatibility.
- Important symbols: wrapper entry points such as `free_undo_list`, `maybe_save_line`, `maybe_replace_line`, `ding`, `crlf`, `alphabetic`, `completion_matches`, `username_completion_function`, and `filename_completion_function`.
- Dependencies: depends only on public-ish readline declarations from `rlstdc.h` and `rltypedefs.h`, plus external `rl_*` symbols defined elsewhere.
- Integration role: preserves source/binary compatibility for older consumers without duplicating behavior.
- Risks: wrappers inherit all current semantics from the modern functions, so compatibility is naming/linkage-oriented rather than behavioral emulation; no warnings or annotations signal deprecation.
- Study notes: low complexity file; useful mainly to understand exported legacy surface area.
