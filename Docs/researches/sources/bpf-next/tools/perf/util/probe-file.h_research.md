# Research: sources/bpf-next/tools/perf/util/probe-file.h

Source group: `group-004559-97d2c7a5bfa4`
Grouped report: `Docs/researches/groups/group-004559-97d2c7a5bfa4_research.md`

## `sources/bpf-next/tools/perf/util/probe-file.h`
- Purpose: public interface and data structures for probe-file operations and probe cache management.
- Important symbols: `struct probe_cache_entry`, `struct probe_cache`, `enum probe_type`, `PF_FL_UPROBE`, `PF_FL_RW`, `for_each_probe_cache_entry`.
- Dependencies/config: exported API is mostly gated by `HAVE_LIBELF_SUPPORT`; without it, only a stub `probe_cache__new()` and empty `probe_cache__delete()` remain.
- Integration role: header used by probe discovery/configuration code to open tracefs files, manage cached probe definitions, and query kernel feature support.
- Risks: compile-time feature gating changes available API surface substantially; callers must tolerate `NULL` caches and missing functions in non-libelf builds.
- Study notes: `probe_type` includes formatting support checks (`X`, string, bitfield), not probe transport types.
