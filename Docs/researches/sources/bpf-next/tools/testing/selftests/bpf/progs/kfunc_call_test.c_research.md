# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/kfunc_call_test.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kfunc_call_test.c`
Purpose: the main positive suite for kfunc call ABI semantics. It tests integer width/sign behavior (`test1/2/4/5` and asm variant), acquiring/releasing refcounted objects, passing stack memory with size contracts, syscall entry variants, reading/writing helper-returned memory, a static-unused-arg case, and ownership transfer of `bpf_testmod_ctx` into a map `__kptr`. Integration role: this file is the positive counterpart to `kfunc_call_fail.c`.
