# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/iters_css.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/iters_css.c`
Purpose: positive tests for `bpf_for_each(css, ...)` cgroup subtree/ancestor iteration. It acquires root/leaf cgroups from IDs, uses explicit RCU lock/unlock, and counts pre-order descendants, post-order descendants, direct children, and ancestor depth. Risks are cgroup lifetime handling and the requirement that CSS iteration happens under RCU.
