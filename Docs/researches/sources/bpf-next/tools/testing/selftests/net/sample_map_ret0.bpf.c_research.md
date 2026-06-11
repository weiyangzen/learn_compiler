# Research: sources/bpf-next/tools/testing/selftests/net/sample_map_ret0.bpf.c

Source group: `group-004653-273ea32d8979`
Grouped report: `Docs/researches/groups/group-004653-273ea32d8979_research.md`

## `sources/bpf-next/tools/testing/selftests/net/sample_map_ret0.bpf.c`
- Purpose: tiny XDP BPF program intended to always load while exercising control paths for map lookup verification.
- Important symbols/configuration: declares `htab` as `BPF_MAP_TYPE_HASH` and `array` as `BPF_MAP_TYPE_ARRAY`, each with `max_entries=2`; `func()` does two `bpf_map_lookup_elem()` calls and returns `1` on lookup failure, `0` otherwise.
- Dependencies/integration: uses libbpf-style BTF map definitions via `__uint`/`__type` and `SEC(".maps")`; depends on `bpf/bpf_helpers.h` and kernel BPF/XDP loader infrastructure.
- Risks/study notes: intentionally mixes key widths (`__u32 key` for hash, `__u64 key64` for array) to probe verifier/control-path behavior; not a functional packet processor, just a loader sanity sample.
