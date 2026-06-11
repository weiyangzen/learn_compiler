# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgrp_local_storage.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgrp_local_storage.c`
- Purpose: broad selftest harness for cgroup local storage across cgroup v2 and classid-backed cgroup v1. Covers map CRUD (`test_tp_btf()`), cgroup attach storage mutation via sockets (`test_attach_cgroup()`), recursion safety, load-negative cases, sleepable iter/fexit flows, and RCU-lock-related acceptance/rejection.
- Dependencies/integration: uses five skeletons (`cgrp_ls_tp_btf`, `cgrp_ls_recursion`, `cgrp_ls_attach_cgroup`, `cgrp_ls_negative`, `cgrp_ls_sleepable`) plus network/cgroup helpers. Risks/study notes: many tests depend on correct global mode setup via `is_cgroup1`/`target_hid`; coverage is rich but timing and environment assumptions span sockets, iterators, tracepoints, and cgroup-v1 classid plumbing.
