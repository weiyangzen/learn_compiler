# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_task_under_cgroup.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_task_under_cgroup.c`
- Purpose/integration: tests new task/cgroup kfuncs from both `tp_btf` and sleepable LSM contexts.
- Key symbols/deps/risks: ksym declarations for `bpf_cgroup_from_id`, `bpf_task_under_cgroup`, task acquire/release, globals `local_pid`, `cgid`, `remote_pid`. `tp_btf_run` acquires the new task and checks whether it belongs under a target cgroup; `lsm_run` validates the current task is under root cgroup during `BPF_LINK_CREATE`.
