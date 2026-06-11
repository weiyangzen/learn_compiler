# Research: sources/elfutils/libdwfl/argp-std.c

Source group: `group-004712-4dcf498ca214`
Grouped report: `Docs/researches/groups/group-004712-4dcf498ca214_research.md`

## `sources/elfutils/libdwfl/argp-std.c`
CLI helper that builds a standard `argp` parser for creating a `Dwfl` from executables, core files, live PIDs, proc maps, or kernel images. Key pieces are `options`, three `Dwfl_Callbacks` tables, `struct parse_opt`, and `parse_opt()`; it depends on libdwfl reporting/open APIs plus `argp`, `open`, and `__libdw_open_file`. Integration role is front-end session assembly before `dwfl_report_end`; risks/study points are the global `debuginfo_path`, the mode-exclusion logic (`-e` may combine with `--core`, most others may not), and explicit transfer of core `Elf`/fd ownership into `dwfl->user_core` for `dwfl_end()` cleanup.
