# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bitfield_write.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_bitfield_write.c`
Purpose: CO-RE bitfield read/write roundtrip tests. Important symbols: `struct core_reloc_bitfields` with signed/unsigned bitfields and four TC programs using `BPF_CORE_WRITE_BITFIELD` and `BPF_CORE_READ_BITFIELD`. Dependencies/integration: depends on external BTF object `btf__core_reloc_bitfields.bpf.o` via `__btf_path`. Risks/study: good compact reference for CO-RE bitfield relocation and sign-handling.
