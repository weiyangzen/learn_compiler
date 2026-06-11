# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/local_kptr_stash_fail.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/local_kptr_stash_fail.c`
Purpose: negative local-kptr tests. One program tries to exchange a `node_data2 *` into a `node_data __kptr`, the other calls `bpf_obj_drop()` on `&res->node` instead of the object base. Risk theme is exact pointee-type matching and zero-offset release requirements.
