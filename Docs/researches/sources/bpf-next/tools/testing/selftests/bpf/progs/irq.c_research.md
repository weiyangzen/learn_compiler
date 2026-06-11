# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/irq.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/irq.c`
Purpose: verifier selftests for IRQ-disable kfuncs, IRQ-aware spin-lock kfuncs, and sleepability constraints. Key items are `bpf_local_irq_save/restore`, `bpf_copy_from_user_str`, resource locks `lockA/lockB`, and many `__success`/`__failure` programs covering stack-only flag storage, balanced LIFO restore, subprog propagation, flag corruption, ref-array ordering, sleepable helper/global-call rejection inside IRQ-disabled regions, and kfunc-class mismatches. Study note: the file documents the verifier model for “IRQ flag on stack” state as a first-class resource.
