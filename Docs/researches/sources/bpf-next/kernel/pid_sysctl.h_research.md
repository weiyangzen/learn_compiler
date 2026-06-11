# Research: sources/bpf-next/kernel/pid_sysctl.h

Source group: `group-003923-4f790ff763ce`
Grouped report: `Docs/researches/groups/group-003923-4f790ff763ce_research.md`

## `sources/bpf-next/kernel/pid_sysctl.h`
- Purpose: optional per-PID-namespace sysctl support for `vm.memfd_noexec`.
- Important symbols: `pid_mfd_noexec_dointvec_minmax()`, `pid_ns_ctl_table_vm[]`, `register_pid_ns_sysctl_table_vm()`.
- Configuration: only active when both `CONFIG_SYSCTL` and `CONFIG_MEMFD_CREATE` are enabled; otherwise registration is a no-op stub.
- Dependencies: active PID namespace lookup, namespace capability checks, inherited parent enforcement via `pidns_memfd_noexec_scope()`, standard `proc_dointvec_minmax`.
- Integration role: extends pid-namespace policy into the `vm` sysctl hierarchy while enforcing that children cannot set a weaker value than their parent.
- Risks and study notes: the handler computes an effective floor from the parent before writes, so reads/writes observe inheritance constraints rather than raw local state.
