# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/task_under_cgroup.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/task_under_cgroup.c`
- Purpose: tests `bpf_task_under_cgroup()`-style logic by combining an LSM program with a TP_BTF trigger and verifying remote-task cgroup membership checks across `fork()`.
- Important symbols: `FOO` cgroup path; rodata/BSS fields `local_pid`, `remote_pid`, `cgid`; attaches `lsm_run` before `tp_btf_run` so the latter triggers the former.
- Dependencies: `test_task_under_cgroup.skel.h`, cgroup helpers, `bpf_program__attach_lsm()`, `bpf_program__attach_trace()`.
- Integration role: end-to-end security/helper test relying on cross-hook interaction rather than direct test-run execution.
- Risks/study notes: `ASSERT_OK(foo < 0, "cgroup_join_foo")` reads oddly and is worth double-checking; correctness is inferred from BSS `remote_pid` changing away from `local_pid`, not from direct helper return capture.
