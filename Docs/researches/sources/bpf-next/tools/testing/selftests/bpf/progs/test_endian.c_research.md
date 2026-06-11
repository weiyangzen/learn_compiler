# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_endian.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_endian.c`
Endian-helper smoke test that compares runtime `__builtin_bswap*` results with constant-folded `___bpf_swab*` macros. Important globals are `in16/32/64`, `out16/32/64`, and `const16/32/64`. It integrates as compiler/codegen validation for byte-swap support in BPF C.
