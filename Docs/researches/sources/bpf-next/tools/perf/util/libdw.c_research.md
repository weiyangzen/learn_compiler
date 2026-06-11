# Research: sources/bpf-next/tools/perf/util/libdw.c

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/libdw.c`
libdw/libdwfl-backed addr2line and inline-unwinding support. `dso__libdw_dwfl()` lazily opens the DSO into an offline `Dwfl`, `libdw__addr2line()` resolves a source line for an address and optionally walks inline frames via `cu_walk_functions_at`, and `dso__free_libdw()` releases the cached `Dwfl`. Dependencies are perf DSO/symbol/srcline helpers, `dwarf-aux.h`, and elfutils `libdwfl`. Integration role parallels libbfd but uses DWARF facilities directly and stores the `Dwfl` in the DSO. Risks: offline reporting depends on the DSO path being openable, inline unwinding mutates/consumes srcline ownership carefully, and callers must tolerate “not found” as a normal `0` return.
