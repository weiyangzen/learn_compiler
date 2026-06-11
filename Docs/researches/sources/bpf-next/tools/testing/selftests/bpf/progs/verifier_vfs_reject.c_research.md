# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_vfs_reject.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_vfs_reject.c`
- Purpose: negative tests for VFS kfunc misuse: NULL/untrusted/unreleased refs, bad release, type mismatch, invalid buffer size, non-LSM call site, and nullable trusted-pointer deref.
- Key symbols: failures around `bpf_get_task_exe_file`, `bpf_put_file`, `bpf_path_d_path`, and `inode_rename`.
- Dependencies/integration: same LSM/VFS kfunc ecosystem as the accept file; uses `PATH_MAX` buffer sizing and verifier message matching.
- Risks/study notes: strong reference-leak and trusted-pointer policy coverage; exact error text is part of the contract, so verifier diagnostics changes can trip these.
