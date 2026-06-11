# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_kptr_return_fail__local_kptr.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/struct_ops_kptr_return_fail__local_kptr.c`
Negative verifier case for returning a locally allocated object from `bpf_obj_new()`. The program drops the trusted argument and returns a local kptr instead; the expected failure message documents that only known trusted/refcounted pointer classes are allowed.
