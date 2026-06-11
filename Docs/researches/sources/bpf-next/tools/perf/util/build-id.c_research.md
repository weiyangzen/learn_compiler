# Research: sources/bpf-next/tools/perf/util/build-id.c

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/build-id.c`
- Purpose: build-id formatting, cache management, build-id table emission, and cache population for DSOs/kallsyms/vDSO/debug files.
- Important symbols/config: `build_id__mark_dso_hit()`, `build_id__snprintf()`, `build_id_cache__*` family, `perf_session__write_buildid_table()`, `perf_session__cache_build_ids()`, `build_id__init()`, `build_id__is_defined()`, static `no_buildid_cache`.
- Dependencies/integration: very integrated with perf session/machine/DSO infrastructure, filesystem helpers, namespaces, probe/SDT cache support, and optional debuginfod/libelf.
- Risks: many filesystem/linking paths and special cases; relative symlink construction in cache is subtle; cache validity checks only cover some DSO types; lots of operational error handling returns partial success.
- Study notes: conceptually split into three areas: formatting/read helpers, cache directory/link management, and perf-session traversal for read/write/cache actions.
