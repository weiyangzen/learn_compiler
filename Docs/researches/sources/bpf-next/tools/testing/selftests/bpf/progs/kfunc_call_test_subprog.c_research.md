# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/kfunc_call_test_subprog.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kfunc_call_test_subprog.c`
Purpose: checks that kfuncs and ksyms behave correctly across subprogram calls. `f1` resolves `skb->sk`, reads per-CPU `bpf_prog_active`, stores `active_res`, reads socket state through a kfunc-returned `sock *`, and returns the lower bits of another kfunc result. Study note: useful for verifying subprog verification/linkage and per-CPU ksym access together.
