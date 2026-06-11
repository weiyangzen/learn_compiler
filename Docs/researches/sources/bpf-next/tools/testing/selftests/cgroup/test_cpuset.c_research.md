# Research: sources/bpf-next/tools/testing/selftests/cgroup/test_cpuset.c

Source group: `group-004607-cdb5cbb25dd6`
Grouped report: `Docs/researches/groups/group-004607-cdb5cbb25dd6_research.md`

## `sources/bpf-next/tools/testing/selftests/cgroup/test_cpuset.c`
- Purpose: focused permission tests for cpuset migrations and controller toggling on cgroup v2.
- Important symbols: `test_cpuset_perms_object()` checks whether process migration authority depends on parent path permissions rather than the migrated task; `test_cpuset_perms_subtree()` checks controller enable/disable transitions from an unprivileged delegated subtree.
- Dependencies: cpuset controller enabled in v2, cgroup util helpers, uid changes to `TEST_UID`.
- Integration role: narrower than the large shell cpuset matrix; this binary concentrates on permission semantics.
- Risks: deliberately avoids configuring child `cpuset.cpus`, so it isolates permission behavior but not placement semantics; requires privilege to chown cgroup files before dropping uid.
- Study notes: the helper-child model is important here because the parent process stays privileged for cleanup while the action itself is performed unprivileged.
