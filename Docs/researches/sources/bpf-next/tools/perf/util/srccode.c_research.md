# Research: sources/bpf-next/tools/perf/util/srccode.c

Source group: `group-004561-abdf98b9554e`
Grouped report: `Docs/researches/groups/group-004561-abdf98b9554e_research.md`

## `sources/bpf-next/tools/perf/util/srccode.c`
- Purpose: caches mmap’d source files and provides random access to individual source lines.
- Important symbols/config: `struct srcfile` stores filename, mmap, line-start table, and cache links; limits are `MAXSRCCACHE`, `MAXSRCFILES`, `SRC_HTAB_SZ`; `find_sourceline()` returns a non-NUL-terminated line slice and length.
- Dependencies/integration: uses Linux hash/list primitives, `page_size`, `str_hash`, and `pr_debug`; integrates beneath source display code that already knows filename+line.
- Risks/study notes: `find_sourceline()` assumes newline exists when computing `p - l`; last-line-without-newline handling depends on `memchr` result and merits scrutiny. `find_srcfile()` leaks an `fd` if `open()` succeeds but `fstat()` fails. Cache eviction is simple LRU-by-list-tail.
