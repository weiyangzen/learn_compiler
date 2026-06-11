# Research: sources/bpf-next/kernel/nsproxy.c

Source group: `group-003923-4f790ff763ce`
Grouped report: `Docs/researches/groups/group-003923-4f790ff763ce_research.md`

## `sources/bpf-next/kernel/nsproxy.c`
- Purpose: manages `struct nsproxy`, the per-task bundle of namespace pointers, including clone/unshare/setns/exec transitions.
- Important symbols: `init_nsproxy`, `create_new_namespaces()`, `copy_namespaces()`, `unshare_nsproxy_namespaces()`, `switch_task_namespaces()`, `exec_task_namespaces()`, `SYSCALL_DEFINE2(setns, ...)`.
- Dependencies: per-namespace copy/get/put helpers (`copy_mnt_ns`, `copy_pid_ns`, `copy_net_ns`, etc.), credential APIs, `ns_common` install hooks via `validate_ns()`, ptrace permission checks, perf namespace notification.
- Integration role: central task-namespace switchboard. `prepare_nsset()`/`validate_nsset()` stage a future namespace set; `commit_nsset()` is the point-of-no-return that swaps creds, FS roots, IPC semaphores, time namespace state, and `nsproxy`.
- Configuration and behavior: `check_setns_flags()` rejects unsupported `CLONE_NEW*` bits when corresponding namespace configs are absent; `UNSHARE_EMPTY_MNTNS` is translated to 64-bit `CLONE_EMPTY_MNTNS`.
- Risks and study notes: error unwinding is long and ordered; reference/active-namespace accounting must stay balanced. `setns()` validates all requested namespaces before committing, which avoids partial task mutation.
