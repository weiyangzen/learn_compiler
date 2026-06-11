# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_dev.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_dev.c`
Purpose: validates BPF device-cgroup enforcement for mknod, read, and write permissions.

Important symbols/configuration: helper functions `test_mknod()`, `test_read()`, and `test_write()` wrap expected success or `EPERM`. The test joins a cgroup, loads `dev_cgroup.skel.h`, attaches `bpf_prog1`, then runs allow/deny subtests against known device nodes and majors/minors.

Dependencies/integration: real filesystem device operations plus cgroup BPF attachment.

Risks: depends on presence/behavior of `/dev/null`, `/dev/zero`, `/dev/random`, `/dev/urandom` and permission to create/remove test device nodes. A bare open on unauthorized devices is expected to fail before read/write.

Study notes: visible code shows policy outcomes but not rule logic; the hidden BPF program likely keys on type/major/minor tuples.
