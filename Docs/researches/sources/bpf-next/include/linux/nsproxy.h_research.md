# Research: sources/bpf-next/include/linux/nsproxy.h

Source group: `group-003793-afbbbfa5b306`
Grouped report: `Docs/researches/groups/group-003793-afbbbfa5b306_research.md`

## `sources/bpf-next/include/linux/nsproxy.h`
- Purpose: defines the per-task namespace bundle (`struct nsproxy`) and APIs for copying, switching, and deactivating namespace sets.
- Important symbols/config: `struct nsproxy` holds refs to uts/ipc/mnt/pid-for-children/net/time/time-for-children/cgroup namespaces and a `refcount_t count`; `struct nsset` packages partial namespace installs and `nsset_cred()` exposes mutable creds only for `CLONE_NEWUSER`.
- Dependencies/integration: depends on `sched.h`, `refcount`, `spinlock`; consumed by fork/unshare/exec/exit credential and task namespace transition code.
- Risks/study notes: comments define the locking model: only current may mutate `tsk->nsproxy`, and other-task reads require `task_lock()`. `put_nsproxy()` triggers `deactivate_nsproxy()` on last reference, so teardown has side effects beyond memory free.
