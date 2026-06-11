# Research: sources/bpf-next/tools/perf/util/bpf-event.h

Source group: `group-004546-f1285e6392cc`
Grouped report: `Docs/researches/groups/group-004546-f1285e6392cc_research.md`

## `sources/bpf-next/tools/perf/util/bpf-event.h`
- Purpose: declares BPF perf-event processing helpers and the in-memory containers used to cache BPF program info and metadata.
- Important symbols: `struct bpf_metadata`, `struct bpf_prog_info_node`, `struct btf_node`, plus feature-gated APIs `machine__process_bpf()`, `evlist__add_bpf_sb_event()`, `__bpf_event__print_bpf_prog_info()`, `bpf_metadata_free()`.
- Dependencies/integration: uses compile-time `HAVE_LIBBPF_SUPPORT` to provide either real declarations or no-op stubs.
- Risks/study notes: callers must account for the feature-gated stub behavior when perf is built without libbpf.
