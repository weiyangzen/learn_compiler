# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/cgrp_ls_sleepable.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgrp_ls_sleepable.c`
Sleepable local-storage testbed: iterator-based creation, sleepable fentry access with and without explicit RCU, cgroup1 lookup via kfunc, and `fexit/bpf_local_storage_update` error capture. Main study note is the trust model difference between sleepable trace-RCU and explicit RCU critical sections.
