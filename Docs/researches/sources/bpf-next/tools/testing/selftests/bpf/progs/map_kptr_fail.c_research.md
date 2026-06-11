# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/map_kptr_fail.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/map_kptr_fail.c`
Purpose: negative verifier suite for map kptr access. It covers bad access size/alignment, variable offsets, illegal `bpf_kptr_xchg` targets, wrong-type exchanges, untrusted/trusted class misuse, indirect helper/global-function access through kptr-containing structs, leaked refs, nullable xchg arguments, and scalar stores into kptr slots. Integration role: failure-spec for the APIs used positively in `map_kptr.c`.
