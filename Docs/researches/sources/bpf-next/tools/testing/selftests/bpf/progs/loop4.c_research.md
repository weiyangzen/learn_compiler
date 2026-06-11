# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/loop4.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/loop4.c`
Purpose: socket-program bounded loop with `__pragma_loop_no_unroll`. It iterates 20 times and ORs bit positions into `ret` if `skb->len` is nonzero. Integration role: compact example of explicitly non-unrolled bounded loops.
