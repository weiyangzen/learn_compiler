# Research: sources/bpf-next/tools/testing/selftests/sched_ext/non_scx_kfunc_deny.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/non_scx_kfunc_deny.bpf.c`
Purpose: negative verifier test ensuring SCX-only kfuncs cannot be called from non-SCX struct_ops programs. Key symbols: manual `__ksym` declaration for `scx_bpf_kick_cpu`, TCP congestion-control `struct_ops` sections, and offending `tcp_ca_ssthresh()` call. Dependencies/integration: uses `struct tcp_congestion_ops` instead of sched_ext ops, so verifier should reject load. Study note: this is an access-control/ABI boundary test, not a scheduler test.
