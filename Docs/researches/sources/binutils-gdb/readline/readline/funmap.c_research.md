# Research: sources/binutils-gdb/readline/readline/funmap.c

Source group: `group-000589-44c008713e59`
Grouped report: `Docs/researches/groups/group-000589-44c008713e59_research.md`

## `sources/binutils-gdb/readline/readline/funmap.c`
- Core Readline library source that maps textual function names to command function pointers. This underpins named key bindings and function lookup.
- Important symbols: global `FUNMAP **funmap`, `funmap_program_specific_entry_start`, and functions `rl_add_funmap_entry`, `rl_initialize_funmap`, `rl_funmap_names`; static `default_funmap[]` is the built-in registry.
- Dependencies: `rlconf.h`, `readline.h`, `xmalloc.h`, `qsort`, and external comparator `_rl_qsort_string_compare`. Entries reference a large set of Readline command functions, with conditional additions under `VI_MODE` and `_WIN32`.
- Integration role: library infrastructure, not example code. Higher-level Readline features like named keymaps, init-file parsing, and command dumps depend on this registry being initialized.
- Risks: `rl_add_funmap_entry` does no duplicate-name check and stores `name` pointers without copying them; allocations are per-entry and never freed during normal process lifetime, which is acceptable for library-global initialization but worth noting.
- Study notes: `rl_initialize_funmap` seeds built-ins and records the boundary where program-specific entries may begin; `rl_funmap_names` returns a newly allocated sorted name array while leaving underlying name storage owned elsewhere.
