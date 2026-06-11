# Research: sources/bpf-next/arch/alpha/kernel/syscalls/syscall.tbl

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/kernel/syscalls/syscall.tbl`
- Purpose: canonical Alpha syscall number table used to generate both numeric UAPI constants and the assembly syscall dispatch table.
- Important symbols/config: four-column format `<nr> <abi> <name> <entry>`; `abi` is always `common` here; includes Alpha-specific entries like `alpha_clone`, `alpha_vfork`, `alpha_clone3`, OSF compatibility syscalls, and many `sys_ni_syscall` gaps/reservations.
- Dependencies/integration/risk: consumed by the Makefile’s generator scripts; numbering stability is ABI-critical, and Alpha diverges from other arches for newer syscall numbers as noted near `pidfd_send_signal`.
