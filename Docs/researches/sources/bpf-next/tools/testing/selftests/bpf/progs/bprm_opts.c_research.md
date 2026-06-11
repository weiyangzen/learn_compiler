# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bprm_opts.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bprm_opts.c`
LSM hook `secure_exec` that uses task local storage `secure_exec_task_map` and `bpf_bprm_opts_set()` to set `BPF_F_BPRM_SECUREEXEC` on exec. Role is validating bprm option mutation based on per-task state.
