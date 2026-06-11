# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_vfs_accept.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_vfs_accept.c`
- Purpose: positive tests for newer VFS-related kfuncs and trusted-pointer handling in LSM programs.
- Key symbols: `bpf_get_task_exe_file`, `bpf_put_file`, `bpf_path_d_path`, and `inode_rename` trusted/null-checked dereference example.
- Dependencies/integration: sleepable and non-sleepable LSM hooks, `bpf_tracing.h`, `bpf_experimental.h`, and `vmlinux.h`.
- Risks/study notes: documents the accepted trusted-pointer flows, including embedded trusted members like `file->f_path`; useful complement to the reject file.
