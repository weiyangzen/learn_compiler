# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_get_current_cgroup_id.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_get_current_cgroup_id.c`
Purpose: verifies a BPF program can obtain the current task’s cgroup ID and match user-space observation.

Important symbols/configuration: joins a test cgroup, loads and attaches `get_cgroup_id_kern`, sets `skel->bss->expected_pid`, triggers via `nanosleep`, then compares `skel->bss->cg_id` to `get_cgroup_id(TEST_CGROUP)`.

Dependencies/integration: relies on the skeleton’s chosen attach hook around `nanosleep` and on cgroup helpers.

Risks: narrow smoke test; if attachment target changes in the unseen program, the trigger syscall assumption matters.

Study notes: clean example of BSS-mediated input/output around a trace-style selftest.
