# Research: sources/bpf-next/tools/perf/tests/sdt.c

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/sdt.c`
- Purpose: validates that SDT probes embedded in the running binary are discovered and cached.
- Important symbols/config: `target_function()` emits `DTRACE_PROBE(perf, test_target)`; `build_id_cache__add_file()` inserts the current binary into the build-id cache; `search_cached_probe()` opens the probe cache and looks for `sdt_perf:test_target`.
- Dependencies/integration: gated by both `HAVE_SDT_EVENT` and `HAVE_LIBELF_SUPPORT`; uses build-id cache and probe-cache APIs.
- Risks/study notes: this is a cache-discovery test, not a full tracing test. It proves ELF/SDT scanning and cache population, not end-to-end event collection.
