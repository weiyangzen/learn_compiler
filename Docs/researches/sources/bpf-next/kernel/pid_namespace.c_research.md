# Research: sources/bpf-next/kernel/pid_namespace.c

Source group: `group-003923-4f790ff763ce`
Grouped report: `Docs/researches/groups/group-003923-4f790ff763ce_research.md`

## `sources/bpf-next/kernel/pid_namespace.c`
- Purpose: PID namespace creation, destruction, reaping, reboot behavior, and `/proc/.../ns/pid*` operations.
- Important symbols: `create_pid_namespace()`, `copy_pid_ns()`, `put_pid_ns()`, `zap_pid_ns_processes()`, `reboot_pid_ns()`, `pidns_operations`, `pidns_for_children_operations`.
- Dependencies: `ns_common` init/free, namespace tree registration, PID sysctl registration, user-namespace ownership and ucounts, task signaling/waiting, workqueue-delayed destruction.
- Integration role: glues namespace lifecycle to process creation and exit. New namespaces get sysctls, namespace IDs, owner tracking, and a cache sized for their nesting level.
- Security and policy: `pidns_install()` requires `CAP_SYS_ADMIN` in both the target namespace owner and the installing creds, and only allows entering the current PID namespace or a descendant.
- Risks and study notes: teardown is deferred and can cascade up parent PID namespaces when refs hit zero. `zap_pid_ns_processes()` relies on killing remaining tasks, ignoring `SIGCHLD`, and waiting until only the reaper remains.
