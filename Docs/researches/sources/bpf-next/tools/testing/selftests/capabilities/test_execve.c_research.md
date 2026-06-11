# Research: sources/bpf-next/tools/testing/selftests/capabilities/test_execve.c

Source group: `group-004607-cdb5cbb25dd6`
Grouped report: `Docs/researches/groups/group-004607-cdb5cbb25dd6_research.md`

## `sources/bpf-next/tools/testing/selftests/capabilities/test_execve.c`
- Purpose: end-to-end test of Linux capability propagation across namespaces, uid changes, ambient capabilities, and SUID/SGID exec.
- Important symbols: `create_and_enter_ns()` builds either a privileged mount namespace or a user+mount namespace and programs uid/gid maps; `fork_wait()` is the local test harness primitive; `exec_validate_cap()` / `exec_other_validate_cap()` delegate the post-exec assertion to `validate_cap`.
- Dependencies: `cap-ng`, `prctl(PR_CAP_AMBIENT, ...)`, user namespaces, mount namespaces, file ownership/mode changes, tmpfs mounting.
- Integration role: sets up controlled binaries (`validate_cap`, SUID/SGID copies) in a private tmpfs and then checks expected effective/permitted/inheritable/ambient bits under multiple identities.
- Risks: privilege model is complex and environment-sensitive; many tests are skipped without outer privilege; file-copy helper `copy_fromat_to()` assumes tmpfs/no short writes; correctness depends on helper binary presence.
- Study notes: this is primarily a capability transition matrix encoded procedurally; the comments like `Root +ia, suidnonroot => ip` are the most important study anchors.
