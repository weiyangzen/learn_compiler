# Research: sources/binutils-gdb/binutils/size.c

Source group: `group-000162-12f4bb094aea`
Grouped report: `Docs/researches/groups/group-000162-12f4bb094aea_research.md`

## `sources/binutils-gdb/binutils/size.c`
- Purpose: implementation of the `size` CLI, reporting section sizes in Berkeley, GNU, or SysV formats for objects, archives, and core files via BFD.
- Important symbols: option state (`radix`, `selected_output_format`, `show_totals`, `show_common`, `target`), `display_file()`/`display_archive()`/`display_bfd()`, `calculate_common_size()`, `print_berkeley_or_gnu_format()`, `print_sysv_format()`, and section walkers `berkeley_or_gnu_sum()`/`sysv_internal_*()`.
- Dependencies: BFD for file/archive/core handling and section/symbol traversal, libiberty `expandargv()`, getopt long options, and common binutils messaging/version helpers.
- Integration role: standalone reporting tool layered over BFD, with logic for archive member traversal and optional `*COM*` symbol-size aggregation.
- Risks and study notes: many printed totals cast `bfd_size_type` down to `unsigned long`, which can truncate on very large objects; output logic is global-state-based and not reusable; empty/nonexistent files only flip `return_code` without much detail; “Berkeley” is consistently misspelled as `BERKLEY` in enum constants but internally harmless.
