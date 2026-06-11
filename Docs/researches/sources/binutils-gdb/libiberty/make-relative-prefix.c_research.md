# Research: sources/binutils-gdb/libiberty/make-relative-prefix.c

Source group: `group-000523-b11275cd02fa`
Grouped report: `Docs/researches/groups/group-000523-b11275cd02fa_research.md`

## `sources/binutils-gdb/libiberty/make-relative-prefix.c`
- Purpose: computes a relocatable prefix by expressing `prefix` relative to `bin_prefix` and rebasing it onto the discovered program location.
- Important symbols/configuration: main worker `make_relative_prefix_1` with `resolve_links` toggle; public APIs are `make_relative_prefix` and `make_relative_prefix_ignore_links`. Helpers `split_directories`, `save_string`, and `free_split_directories` operate on path components.
- Dependencies/integration: integrates `lbasename`, `lrealpath`, `access`, `PATH` searching, and platform separator rules including executable suffixes on DOS/Windows-like hosts.
- Risks/study notes: behavior depends on path-component comparison, not filesystem identity. Path search can allocate on stack via `alloca` or heap depending on size. Relative prefix generation fails if there is no common directory prefix between `bin_prefix` and `prefix`.
