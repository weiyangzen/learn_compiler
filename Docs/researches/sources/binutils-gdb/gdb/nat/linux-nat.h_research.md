# Research: sources/binutils-gdb/gdb/nat/linux-nat.h

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/linux-nat.h`
- Purpose: shared native-Linux LWP-layer declarations used by architecture-specific native code.
- Important symbols/configuration: `SYSCALL_SIGTRAP`, global `have_ptrace_getregset`, and callback/accessor declarations for enumerating LWPs, reading/writing arch-private LWP data, stop state, and forcing an LWP stop.
- Dependencies/integration: binds generic Linux-native support to target-specific LWP bookkeeping via externally provided functions like `for_each_lwp`, `lwp_arch_private_info`, and `linux_stop_lwp`.
- Risks/study notes: this header is mostly contract. Bugs usually come from clients violating the expected semantics of “stopped”, stop reason, or per-LWP arch-private ownership.
