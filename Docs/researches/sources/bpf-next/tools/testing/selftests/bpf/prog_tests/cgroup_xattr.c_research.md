# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_xattr.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_xattr.c`
- Purpose: exercises cgroup xattr helpers in two ways: `RUN_TESTS(cgroup_read_xattr)` and a manual `test_read_cgroup_xattr()` that creates parent/child cgroups with distinct xattrs and triggers a BPF check by opening `TMP_FILE`.
- Dependencies/integration: uses `read_cgroupfs_xattr.skel.h`, `cgroup_read_xattr.skel.h`, and helper APIs `set_cgroup_xattr()`, `test__join_cgroup()`. Risks/study notes: relies on filesystem/xattr support and BPF-side matching through BSS flags `found_value_a`/`found_value_b`; cleanup removes temp file and cgroup FDs only.
