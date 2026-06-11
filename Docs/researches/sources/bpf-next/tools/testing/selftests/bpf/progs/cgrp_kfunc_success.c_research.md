# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/cgrp_kfunc_success.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgrp_kfunc_success.c`
Positive cgroup-kfunc tests gated to a target `pid`, covering acquire/release of tracepoint arguments, leaving acquired refs in a map, `bpf_kptr_xchg`, RCU-protected map get, ancestor traversal, and `bpf_cgroup_from_id`, plus a `syscall` program `test_cgrp_from_id_ns`. Role is validating trusted/reference-carrying cgroup pointer flows.
