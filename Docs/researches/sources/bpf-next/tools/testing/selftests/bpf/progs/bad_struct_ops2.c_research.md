# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bad_struct_ops2.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bad_struct_ops2.c`
Minimal failing struct_ops object: one unused `SEC("struct_ops/foo")` function `foo()` and no matching struct_ops map. Its whole role is to test loader rejection of a struct_ops program that lacks attachment information; no runtime dependencies beyond `linux/bpf.h` and `bpf_helpers.h`.
