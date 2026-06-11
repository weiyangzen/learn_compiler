# Research: sources/bpf-next/tools/perf/util/bpf-filter.c

Source group: `group-004546-f1285e6392cc`
Grouped report: `Docs/researches/groups/group-004546-f1285e6392cc_research.md`

## `sources/bpf-next/tools/perf/util/bpf-filter.c`
- Purpose: parses user filter expressions and attaches a fixed BPF sample-filter program that evaluates those expressions inside the kernel to accept/drop perf samples.
- Important symbols: `sample_table` maps filter terms to required `PERF_SAMPLE_*` bits and user hints; `get_filter_entries()` linearizes parsed expressions into `perf_bpf_filter_entry[]`; `perf_bpf_filter__prepare()` chooses between a private skeleton instance and a shared pinned-object path; `perf_bpf_filter__pin()` / `__unpin()` manage the shared BPF filesystem deployment.
- Dependencies: depends on libbpf/BPF skeletons (`sample_filter_bpf`), the flex/bison parser outputs, perf `evsel` fd matrices, thread maps, procfs TGID lookup, capability checks, and pinned BPF filesystem objects.
- Integration role: this is perf’s kernel-side sample filtering mechanism. It pushes predicate evaluation out of userspace and tracks dropped samples via a BPF map.
- Risks: GROUP expressions are supported but nesting is explicitly not; shared pinned mode is global and keyed through mutable BPF maps (`filters`, `event_hash`, `idx_hash`, `dropped`); non-root per-thread mode depends on reading `/proc/<tid>/status` and may miss dead threads; cleanup is global via `pinned_filters`, so ownership is process-wide rather than per-evsel.
- Study notes: the two execution modes matter most. Root/system-wide use loads a private program/map set; non-root no-CPU-target use reuses pinned shared objects and allocates an index into shared maps.
