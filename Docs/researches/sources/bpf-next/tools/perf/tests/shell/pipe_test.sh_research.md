# Research: sources/bpf-next/tools/perf/tests/shell/pipe_test.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/pipe_test.sh`
Exercises pipe-mode interoperability among `perf record`, `perf report`, and `perf inject`, especially build-id injection options. It sources `perf_has_symbol.sh`, gates on symbol `noploop`, defines workload `perf test -w noploop` (with s390x adjustment), and validates that symbol resolution survives various record/inject/report piping and file combinations. Dependencies are symbolized test workloads, `perf inject` options `-B/-b/--buildid-all/--mmap2-buildid-all`, and `grep` checks on report output. Integration role is coverage of streaming perf.data workflows. Risk: tests assume stable symbol names and pipe semantics across architectures.
