# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_preorder.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_preorder.c`
Purpose: tests preorder execution semantics across parent and child cgroups for multi-attached getsockopt programs.

Important symbols/configuration: `run_getsockopt_test()` attaches `child`/`child_2` first, verifies ordering with and without `BPF_F_PREORDER`, then adds `parent`/`parent_2` and checks combined execution order in `skel->bss->result`. `all_preorder` controls whether every attach uses preorder.

Dependencies/integration: uses `cgroup_preorder.skel.h`, cgroup helpers, and a socket exercised via `getsockopt(IP_TOS)`.

Risks: exact-order assertions depend on subtle execution semantics across hierarchy levels and per-cgroup program ordering.

Study notes: the two expected sequences document the intended interplay between local per-cgroup ordering and ancestor-before-descendant execution.
