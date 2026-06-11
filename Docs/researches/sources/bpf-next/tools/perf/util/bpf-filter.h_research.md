# Research: sources/bpf-next/tools/perf/util/bpf-filter.h

Source group: `group-004546-f1285e6392cc`
Grouped report: `Docs/researches/groups/group-004546-f1285e6392cc_research.md`

## `sources/bpf-next/tools/perf/util/bpf-filter.h`
- Purpose: declares the parsed filter expression structure and the public BPF filter lifecycle APIs.
- Important symbols: `struct perf_bpf_filter_expr`, `PERF_BPF_FILTER_PIN_PATH`, and feature-gated APIs for parse/prepare/destroy/lost-count/pin/unpin.
- Dependencies/integration: binds the parser, skeleton, and evsel attachment paths behind a small API surface.
- Risks/study notes: without `HAVE_BPF_SKEL`, most operations become `-EOPNOTSUPP`; callers need to handle that explicitly.
