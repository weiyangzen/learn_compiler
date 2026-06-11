# Research: sources/bpf-next/tools/perf/util/session.c

Source group: `group-004560-a6750f57bfd8`
Grouped report: `Docs/researches/groups/group-004560-a6750f57bfd8_research.md`

## `sources/bpf-next/tools/perf/util/session.c`
- Purpose: central session engine for opening `perf.data`, validating headers, byte-swapping records, parsing samples, ordering events, decompressing embedded streams, dispatching to `perf_tool`, and cleaning up session state.
- Important symbols/config: `__perf_session__new()`, `perf_session__open()`, `perf_session__process_events()`, `machines__deliver_event()`, `perf_session__process_user_event()`, `perf_event__swap_ops[]`, and the `reader`/`decomp` machinery for mmap-based and decompressed traversal.
- Dependencies: `perf_data`, `evlist`/`evsel`, `machines`/`thread`, `auxtrace`, `ordered-events`, `trace-event`, compression (`zstd`), progress UI, and many record-specific helpers (`branch`, `sample-raw`, `stat`, `perf_regs`, `annotate`).
- Integration role: this is the hub between raw on-disk/in-pipe record streams and higher-level tooling callbacks; it also manages guest machines, kernel maps, deferred callchains, lost-event accounting, and end-of-run warnings.
- Risks: cross-endian handling is broad but incomplete for `PERF_RECORD_SCHEDSTAT_*` (`FIXME` stubs); deferred-callchain buffering copies raw sample events and can retain memory until a later match or final flush; ordering/decompression/mmap paths have many stateful invariants (`one_mmap`, `active_decomp`, file offsets) that are easy to break.
- Study notes: `machines__deliver_event()` is the main type-based dispatcher for kernel/user records; `perf_session__process_user_event()` handles metadata/control records; `perf_event__attr_swap()` and `perf_event__swap_ops[]` are the ABI-sensitive record-layout logic worth reading first when studying file compatibility.
