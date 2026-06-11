# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/loop6.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/loop6.c`
Purpose: bounded traversal of scatter-gather lists in a `virtqueue_add_sgs` kprobe. It defines helpers to read chained `scatterlist` entries, sums lengths separately for outbound and inbound SG sets, and stores `result = length2 - length1`, guarded by `run_once`. The `WORKAROUND` comment is important: verifier complexity forces `SG_MAX` down from the realistic large value.
