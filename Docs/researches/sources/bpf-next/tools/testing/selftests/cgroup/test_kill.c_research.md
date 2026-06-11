# Research: sources/bpf-next/tools/testing/selftests/cgroup/test_kill.c

Source group: `group-004607-cdb5cbb25dd6`
Grouped report: `Docs/researches/groups/group-004607-cdb5cbb25dd6_research.md`

## `sources/bpf-next/tools/testing/selftests/cgroup/test_kill.c`
- Purpose: tests `cgroup.kill` on simple, hierarchical, and forkbomb populations.
- Important symbols: `cg_kill_wait()` writes `cgroup.kill` and waits on `cgroup.events`; `child_fn()` and `forkbomb_fn()` generate stable and explosive process populations; each `test_cgkill_*` case verifies eventual `populated 0`.
- Dependencies: cgroup util helpers plus pid waiting helper from `pidfd.h`.
- Integration role: regression coverage for cgroup-wide kill semantics and notification behavior.
- Risks: forkbomb case is intentionally aggressive; success depends on correct event propagation and cleanup of all descendants.
- Study notes: conceptually this is the `cgroup.kill` counterpart to freezer tests: same population patterns, but terminal teardown rather than suspend semantics.
