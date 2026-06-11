# Research: sources/binutils-gdb/gdb/fbsd-tdep.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/fbsd-tdep.c`
Purpose: FreeBSD-wide GDB target glue for core files, `info proc`, signal/AUXV decoding, TLS lookup, vDSO discovery, and ABI registration. Important symbols/config: large sets of FreeBSD ABI constants, `kinfo_proc_layout_*`, per-`gdbarch` cache `fbsd_gdbarch_data`, per-program-space cache `fbsd_pspace_data`, and `fbsd_init_abi` wiring many `set_gdbarch_*` hooks. Dependencies/integration: sits on top of BFD ELF note access, target memory reads, thread/core infrastructure, and `fbsd-tdep.h`; it bridges FreeBSD kernel/core-note layouts into generic GDB services. Risks/study: many hard-coded structure offsets and OS-version conditionals can drift with kernel ABI changes; `fbsd_get_syscall_number` intentionally errors because native code obtains it elsewhere; good study anchors are `fbsd_make_corefile_notes`, `fbsd_core_info_proc_*`, `fbsd_get_siginfo_type`, TLS helpers, and vDSO parsing.
