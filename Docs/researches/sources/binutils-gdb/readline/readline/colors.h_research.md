# Research: sources/binutils-gdb/readline/readline/colors.h

Source group: `group-000586-7776d4c3576d`
Grouped report: `Docs/researches/groups/group-000586-7776d4c3576d_research.md`

## `sources/binutils-gdb/readline/readline/colors.h`
- Purpose: declares readline’s internal color data structures, enums, and helper APIs shared by color parsing and display code.
- Important symbols: `struct bin_str`, `COLOR_EXT_TYPE`, extern `_rl_color_indicator[]`, extern `_rl_color_ext_list`, `FILETYPE_INDICATORS`, `enum indicator_no`, `enum filetype`, and `C_PREFIX`.
- Configuration: provides a local `bool` fallback when `<stdbool.h>` is unavailable, including a Tandem-specific `_Bool` workaround.
- Dependencies: minimal header surface, but enum ordering and array declarations must match implementation files such as color parsing and `colors.c`.
- Integration role: this is effectively the ABI contract for readline’s internal color subsystem: indicator indices, extension lists, and output helpers all depend on it.
- Risks: enum/index ordering is fragile because arrays are indexed by `indicator_no`; `FILETYPE_INDICATORS` must stay aligned with `enum filetype`; fallback `bool` typedefs can interact awkwardly with foreign code if included broadly.
- Study notes: read this before `colors.c`; it defines the meaning of each indicator slot and clarifies that extension coloring is a linked list, not a hash table.
