# Research: sources/bpf-next/tools/testing/selftests/bpf/test_kmods/bpf_testmod.h

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_kmods/bpf_testmod.h`
- **Purpose:** Shared ABI header for `bpf_testmod` tracepoints, struct_ops, and iterator/test contexts.
- **Key symbols/config:** Read/write/writable ctx structs; `bpf_iter_testmod_seq`; struct_ops type definitions `bpf_testmod_ops`, `ops2`, `ops3`, `bpf_testmod_st_ops`, `bpf_testmod_multi_st_ops`.
- **Dependencies/integration/risk notes:** Layout matters for BTF/struct_ops/tracepoint consumers. The many trampoline pointer fields in `bpf_testmod_ops` are deliberate capacity tests.
