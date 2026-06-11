# Research: sources/bpf-next/tools/perf/util/bpf-event.c

Source group: `group-004546-f1285e6392cc`
Grouped report: `Docs/researches/groups/group-004546-f1285e6392cc_research.md`

## `sources/bpf-next/tools/perf/util/bpf-event.c`
- Purpose: handles BPF-related perf events and synthesizes BPF sideband records (`PERF_RECORD_KSYMBOL`, `PERF_RECORD_BPF_EVENT`, optionally `PERF_RECORD_BPF_METADATA`) from live kernel BPF program state.
- Important symbols: `machine__process_bpf()` and `machine__process_bpf_event_load()` annotate kernel maps/DSOs for loaded programs; `perf_event__synthesize_one_bpf_prog()` extracts `bpf_prog_info` and emits synthetic records; metadata support centers on `bpf_metadata_create()` and `synthesize_perf_record_bpf_metadata()`.
- Dependencies: depends on libbpf/BTF APIs, perf environment storage (`perf_env__insert_bpf_prog_info`, BTF caches), kernel kallsyms parsing, and synthetic event delivery helpers.
- Integration role: connects live kernel BPF program metadata to perf’s symbolization/annotation pipeline so JITed BPF code can appear as named synthetic symbols and carry extra metadata.
- Risks: strong kernel/libbpf feature dependence; duplicate sideband races are explicitly handled by ignoring duplicate env insertions; BPF metadata extraction only works when the program exposes specially named `.rodata` variables with `bpf_metadata_` prefix and when string-capable libbpf support is compiled in.
- Study notes: separate the two concerns: normal BPF program symbol synthesis and optional metadata synthesis. The latter is guarded by `HAVE_LIBBPF_STRINGS_SUPPORT` and is orthogonal to basic ksymbol generation.
