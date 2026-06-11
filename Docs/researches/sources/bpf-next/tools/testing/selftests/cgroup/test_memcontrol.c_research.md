# Research: sources/bpf-next/tools/testing/selftests/cgroup/test_memcontrol.c

Source group: `group-004607-cdb5cbb25dd6`
Grouped report: `Docs/researches/groups/group-004607-cdb5cbb25dd6_research.md`

## `sources/bpf-next/tools/testing/selftests/cgroup/test_memcontrol.c`
- Purpose: main cgroup v2 memory-controller suite covering subtree exposure, current/peak accounting, min/low protection, high/max throttling, reclaim, swap limits, socket accounting, OOM events/group kill, and inotify deletion.
- Important symbols: `alloc_anon*` and `alloc_pagecache*` helpers create controlled workloads; `test_memcg_current_peak()` exercises per-FD `memory.peak` reset semantics; `test_memcg_protection()` models `memory.min`/`memory.low`; `reclaim_until()` validates `memory.reclaim`; `test_memcg_swap_max_peak()` covers `memory.swap.peak`; `test_memcg_sock()` checks socket charge visibility; OOM-group tests exercise `memory.oom.group`.
- Dependencies: cgroup util helpers, tmpfile support, sockets/network stack, swap availability for some tests, inotify, mount options `memory_recursiveprot` and `memory_localevents`.
- Integration role: broadest controller-specific suite in this subset; many later memory-controller changes would likely be validated here.
- Risks: wide environmental surface area and asynchronous stats; some tests rely on kernel timing/flush behavior and use retries; peak-reset semantics are FD-local and easy to misunderstand.
- Study notes: the file groups naturally into accounting (`current/peak/swap peak`), protection (`min/low/high/max/reclaim`), and failure/notification (`oom`, inotify, socket charge propagation) themes.
