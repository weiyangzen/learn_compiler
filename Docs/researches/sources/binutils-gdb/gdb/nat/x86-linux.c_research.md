# Research: sources/binutils-gdb/gdb/nat/x86-linux.c

Source group: `group-000334-ff4997df12fa`
Grouped report: `Docs/researches/groups/group-000334-ff4997df12fa_research.md`

## `sources/binutils-gdb/gdb/nat/x86-linux.c`
Purpose: x86/Linux native helper code for per-LWP debug-register dirty state, arch-size detection, shadow-stack capability probing, and 32-bit TLS descriptor transfer. Important symbols: `arch_lwp_info`, `lwp_set_debug_registers_changed`, `lwp_debug_registers_changed`, `x86_linux_new_thread`, `x86_linux_prepare_to_resume`; `x86_linux_ptrace_get_arch_size` reads `cs`/`ds` from `user_regs_struct`; `x86_check_ssp_support` combines CPUID `bit_SHSTK` with `PTRACE_GETREGSET NT_X86_SHSTK`; `i386_ptrace_get_tls_data` / `set_tls_data` loop over the initial TLS GDT entries. Integration: supports both dreg programming and tdesc selection. Risks/study notes: selector-based `is_64bit`/`is_x32` checks assume Linux ABI-fixed segment values; SSP probing distinguishes `EINVAL` from `ENODEV`; per-LWP private info is lazily allocated.
