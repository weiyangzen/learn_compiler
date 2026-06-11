# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/rcu_read_lock.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/rcu_read_lock.c`
- Purpose: validates verifier enforcement and runtime behavior of `bpf_rcu_read_lock()` regions, rcuptr acquisition/use, and related sleepable/non-sleepable constraints.
- Key symbols/config: `test_success()` selectively autoloads many programs before load/attach and checks task storage/cgroup ID; `test_inproper_region()` and `test_rcuptr_misuse()` iterate named negative programs expected to fail load.
- Dependencies/integration: `rcu_read_lock.skel.h`, cgroup helpers (`test__join_cgroup`, `get_cgroup_id`), `sys_gettid()`, autoload toggling by program name.
- Risks/study notes: most semantics are verifier-side; spelling `inproper_region_tests` is preserved from source. This file is useful for cataloging many invalid patterns by program name.
