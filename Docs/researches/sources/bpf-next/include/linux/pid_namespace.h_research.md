# Research: sources/bpf-next/include/linux/pid_namespace.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/pid_namespace.h`
- Purpose: PID namespace state and helpers.
- Important symbols/config: `struct pid_namespace`, `MAX_PID_NS_LEVEL`, `PIDNS_ADDING`, memfd sysctl scope constants, APIs like `copy_pid_ns()`, `zap_pid_ns_processes()`, `reboot_pid_ns()`, `task_active_pid_ns()`, `pidns_is_ancestor()`.
- Dependencies/integration: ties PID namespaces to user namespaces, sysctls, nsfs/common namespace infra, workqueues, IDR allocation, and child reaper management.
- Risks/study notes: behavior is heavily config-gated (`CONFIG_PID_NS`, `CONFIG_SYSCTL`, `CONFIG_MEMFD_CREATE`). The `pidns_memfd_noexec_scope()` walk over parent namespaces shows that some policy is inherited/maximized across the namespace chain.
