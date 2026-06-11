# Research: sources/bpf-next/tools/perf/util/bpf-utils.h

Source group: `group-004546-f1285e6392cc`
Grouped report: `Docs/researches/groups/group-004546-f1285e6392cc_research.md`

## `sources/bpf-next/tools/perf/util/bpf-utils.h`
- Purpose: declares the contiguous `bpf_prog_info` blob format and helper APIs, with feature gating on libbpf availability/version.
- Important symbols: `ptr_to_u64`, `LIBBPF_CURRENT_VERSION_GEQ`, optional `HAVE_LIBBPF_STRINGS_SUPPORT`, `enum perf_bpil_array_types`, `struct perf_bpil`, and the `get_bpf_prog_info_linear()` / `bpil_*` helpers.
- Dependencies/integration: documents how perf serializes BPF program info arrays and rehydrates them later.
- Risks/study notes: array-type enum ordering must match the descriptor table in `bpf-utils.c`; the header comments are useful because they describe the intended file-format usage, not just the C API.
