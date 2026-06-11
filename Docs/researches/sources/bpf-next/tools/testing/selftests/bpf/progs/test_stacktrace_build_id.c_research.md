# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_stacktrace_build_id.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_stacktrace_build_id.c`
- Purpose/integration: captures user stack IDs and corresponding build-ID stack traces from a `kprobe`.
- Key symbols/deps/risks: `control_map` can disable capture, `stackid_hmap` records seen stack IDs, `stackmap` is a `BPF_MAP_TYPE_STACK_TRACE` with `BPF_F_STACK_BUILD_ID`, and `stack_amap` stores full `bpf_get_stack()` output by stack ID. Assumes stack IDs fit within the array/hash sizing and silently skips negative IDs.
