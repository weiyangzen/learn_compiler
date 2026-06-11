# Research: sources/binutils-gdb/gdb/netbsd-tdep.c

Source group: `group-000334-ff4997df12fa`
Grouped report: `Docs/researches/groups/group-000334-ff4997df12fa_research.md`

## `sources/binutils-gdb/gdb/netbsd-tdep.c`
Purpose: NetBSD common ABI support shared across architectures. Important symbols: `nbsd_pc_in_sigtramp`; explicit NetBSD signal-number enum and the two translation functions `nbsd_gdb_signal_from_target` / `nbsd_gdb_signal_to_target`; `nbsd_skip_solib_resolver`; synthesized `siginfo` type machinery stored in `nbsd_gdbarch_data`; `nbsd_info_proc_mappings_header` / `_entry`; `nbsd_init_abi` installs syscall XML and ABI hooks. Integration: used by NetBSD architecture backends to bind common OS ABI behavior into `gdbarch`. Risks/study notes: signal mapping is manual and must stay aligned with NetBSD numbering; `siginfo` type construction depends on pointer size and addressable-unit size; `nbsd_get_syscall_number` is intentionally an internal-error stub because native wait code supplies syscall numbers directly.
