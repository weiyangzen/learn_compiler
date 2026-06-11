# Research: sources/bpf-next/tools/perf/tests/shell/test_bpf_metadata.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/test_bpf_metadata.sh`
Tests that `PERF_RECORD_BPF_METADATA` is emitted and contains build-time perf version metadata for built-in BPF programs. It checks `libbpf-strings` support, records with a sample filter (`ip > 0`), extracts BPF metadata via `perf script --show-bpf-events`, and compares the `perf_version` field against `perf version`. Dependencies are built-in BPF program metadata support and script-side BPF event rendering. Integration role is metadata ABI validation for perf-shipped BPF programs. Risk: awk parsing depends on current `perf script` metadata formatting.
