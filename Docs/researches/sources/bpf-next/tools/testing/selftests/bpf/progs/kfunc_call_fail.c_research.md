# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/kfunc_call_fail.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kfunc_call_fail.c`
Purpose: negative kfunc argument and lifetime tests. It covers bad syscall buffer sizes, nullable syscall args, writing into read-only returned memory, use-after-release on returned buffers, OOB reads, non-const size rejection, acquiring non-struct memory as a referenced object, and pointer-type mismatch for context arguments. Risk theme is “kfunc-provided memory has strict size, mutability, and ownership rules.”
