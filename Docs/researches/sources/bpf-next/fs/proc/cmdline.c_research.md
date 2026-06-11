# Research: sources/bpf-next/fs/proc/cmdline.c

Source group: `group-003652-a4983298a27f`
Grouped report: `Docs/researches/groups/group-003652-a4983298a27f_research.md`

## `sources/bpf-next/fs/proc/cmdline.c`
- Purpose: implements `/proc/cmdline`.
- Important symbols: `cmdline_proc_show()`, `proc_cmdline_init()`.
- Dependencies: global `saved_command_line` and `saved_command_line_len`, proc single-file helpers.
- Integration role: simple init-time proc entry exposing the kernel command line; marks the entry permanent and sets `pde->size`.
- Risks: low; output ABI is just the saved command line plus newline.
- Study notes: this file is minimal but shows the common `proc_create_single()` + `pde_make_permanent()` pattern used for stable proc entries.
