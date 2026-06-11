# Research: sources/bpf-next/tools/bpf/bpftool/pids.c

Source group: `group-004416-f0bda6c0f992`
Grouped report: `Docs/researches/groups/group-004416-f0bda6c0f992_research.md`

## `sources/bpf-next/tools/bpf/bpftool/pids.c`
- Purpose: builds and emits per-object PID reference tables using a BPF iterator skeleton, with no-op stubs when skeleton support is compiled out.
- Important symbols: `build_obj_refs_table()`, `delete_obj_refs_table()`, `emit_obj_refs_json()`, `emit_obj_refs_plain()`, `add_ref()`, and the feature-gated stub/real split under `BPFTOOL_WITHOUT_SKELETONS`.
- Dependencies: generated iterator skeletons (`skeleton/pid_iter.h`, `pid_iter.skel.h`), libbpf iterator APIs, `hashmap`, and globals from `main.h`.
- Integration role: enrichment backend used by `map.c` and `link.c` to show which processes reference a given BPF object and, when available, its `bpf_cookie`.
- Risks: silently degrades to “no refs” support when iterators/skeletons are unavailable; iterator buffer parsing assumes exact multiples of `struct pid_iter_entry`; deduplication is PID-based only.
- Study notes: this is a good example of bpftool using its own generated skeletons internally, and of how build-time feature gates swap full implementations for inert stubs.
