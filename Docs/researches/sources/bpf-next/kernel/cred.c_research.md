# Research: sources/bpf-next/kernel/cred.c

Source group: `group-003910-b2319dd44c5a`
Grouped report: `Docs/researches/groups/group-003910-b2319dd44c5a_research.md`

## `sources/bpf-next/kernel/cred.c`
Purpose: core credential lifecycle management for tasks: allocation, copy-on-change, fork/exec handling, commit/abort, RCU reclamation, and filesystem/security comparisons.

Important symbols/configuration:
- `cred_jar` slab cache backs `struct cred`.
- Core APIs: `prepare_creds()`, `prepare_exec_creds()`, `commit_creds()`, `abort_creds()`, `prepare_kernel_cred()`, `copy_creds()`, `get_task_cred()`.
- Reclamation path is `__put_cred()` → `put_cred_rcu()`.

Dependencies/integration:
- Tied to LSM hooks, keyrings, user namespaces, group info, ucounts/RLIMIT_NPROC accounting, proc connector notifications, and RCU pointer replacement.
- `commit_creds()` updates both `task->real_cred` and `task->cred` together.

Risks:
- Refcount and namespace/accounting symmetry is critical; leaks or premature drops would be catastrophic.
- `commit_creds()` includes ordering for dumpability vs ptrace visibility; that barrier is security-sensitive.
- `copy_creds()` has divergent behavior for thread sharing vs new user namespaces.

Study notes:
- The main lifecycle is `prepare_*` → mutate fields/LSM state → `commit_creds()` or `abort_creds()`.
- `cred_cap_issubset()` is the key privilege-change test that drives dumpability reset logic.
