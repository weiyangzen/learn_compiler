# Research: sources/bpf-next/scripts/dtc/util.c

Source group: `group-004185-cff8d419c085`
Grouped report: `Docs/researches/groups/group-004185-cff8d419c085_research.md`

## `sources/bpf-next/scripts/dtc/util.c`
- Purpose: common utility implementation for dtc command-line tools and libfdt-based file I/O helpers.
- Important symbols/configuration: allocation/string helpers `xstrdup`, `xasprintf*`, `join_path`; encoding helpers `get_escape_char()`, `util_is_printable_string()`; DTB file I/O `utilfdt_read*()` and `utilfdt_write*()`; formatting helpers `utilfdt_decode_type()`, `utilfdt_print_data()`, `util_usage()`, `util_version()`.
- Dependencies: standard C/POSIX APIs plus `libfdt.h`, `util.h`, and generated `version_gen.h`.
- Integration role: shared runtime support across dtc frontends, especially file reading/writing and consistent CLI help/version output.
- Risks and study notes: `utilfdt_read_err()` returns `*len = bufsize`, not the final byte count `offset`, which matters when callers interpret length as bytes read; `utilfdt_write_err()` uses `fdt_totalsize(blob)`, so it assumes the blob header is valid before writing.
