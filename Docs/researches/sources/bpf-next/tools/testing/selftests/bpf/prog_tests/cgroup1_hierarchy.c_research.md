# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup1_hierarchy.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup1_hierarchy.c`
Purpose: tests BPF access to cgroup v1 hierarchy ancestry/IDs through LSM-triggered validation paths.

Important symbols/configuration: `bpf_cgroup1()`, `bpf_cgroup1_sleepable()`, and `bpf_cgroup1_invalid_id()` all attach an LSM program first, then trigger it by attaching an fentry program; success or failure of the second attach is the observable outcome. `test_cgroup1_hierarchy()` configures classid/cgroup1 environment, obtains hierarchy ID for `"net_cls"`, and runs subtests varying ancestor cgroup ID/level and hierarchy ID.

Dependencies/integration: requires cgroup v1/classid test environment and the generated skeleton. Uses `bpf_program__set_attach_target()` for fentry.

Risks: this is infrastructure-heavy and somewhat indirect: the signal is attach success/failure, not runtime output. It depends on support for both LSM and fentry.

Study notes: the BSS fields being set before each subtest (`target_hid`, `target_ancestor_cgid`, `target_ancestor_level`) are the effective input API to the hidden BPF logic.
