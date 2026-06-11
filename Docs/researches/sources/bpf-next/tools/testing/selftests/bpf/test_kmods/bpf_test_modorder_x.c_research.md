# Research: sources/bpf-next/tools/testing/selftests/bpf/test_kmods/bpf_test_modorder_x.c

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_kmods/bpf_test_modorder_x.c`
- **Purpose:** Minimal module exporting one BPF kfunc returning `'x'`.
- **Key symbols/config:** `bpf_test_modorder_retx`, `BTF_KFUNCS_START(...)`, `bpf_test_modorder_x_set`, module init registering for `BPF_PROG_TYPE_SCHED_CLS`.
- **Dependencies/integration/risk notes:** Paired with module Y to test module/BTF kfunc ordering and registration behavior.
