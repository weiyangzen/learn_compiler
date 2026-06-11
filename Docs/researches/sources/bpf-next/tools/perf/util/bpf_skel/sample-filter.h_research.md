# Research: sources/bpf-next/tools/perf/util/bpf_skel/sample-filter.h

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_skel/sample-filter.h`
- Purpose: shared filter DSL definitions for BPF sample filtering.
- Important symbols/config: `MAX_FILTERS`, hash sizing macros, `enum perf_bpf_filter_op`, `enum perf_bpf_filter_term`, `struct perf_bpf_filter_entry`, `struct idx_hash_key`.
- Dependencies/integration: paired with `sample_filter.bpf.c`; terms intentionally mirror `PERF_SAMPLE_*` numbering.
- Risks: enum ordering is semantically important; comments indicate several unused slots preserved to match sample-bit positions.
- Study notes: `part` encodes subfields for compound sample terms like TID, WEIGHT, DATA_SRC.
