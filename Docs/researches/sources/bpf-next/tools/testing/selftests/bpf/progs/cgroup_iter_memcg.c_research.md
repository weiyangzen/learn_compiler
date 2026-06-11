# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_iter_memcg.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgroup_iter_memcg.c`
Sleepable cgroup iterator that resolves `mem_cgroup` from `cgrp->self`, flushes stats, and stores several page/vm counters into `memcg_query` in `.data.query`. Integration role is memcg helper/kfunc coverage and cross-check of BPF-readable memcg stats.
