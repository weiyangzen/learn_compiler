# Research: sources/binutils-gdb/gdb/nat/aarch64-linux.c

Source group: `group-000332-760403e3e742`
Grouped report: `Docs/researches/groups/group-000332-760403e3e742_research.md`

## `sources/binutils-gdb/gdb/nat/aarch64-linux.c`
- Purpose: Linux thread lifecycle hooks for hardware debug register synchronization plus AArch64/native compat-siginfo and TLS helpers.
- Important symbols/config: `aarch64_linux_prepare_to_resume`, `aarch64_linux_new_thread`, `aarch64_linux_delete_thread`, `aarch64_compat_siginfo_from_siginfo`, `aarch64_siginfo_from_compat_siginfo`, `aarch64_ps_get_thread_area`, and `aarch64_tls_register_count`.
- Dependencies/integration: works with `linux-nat` LWP objects, `arch_lwp_info` dirty bits, `aarch64_get_debug_reg_state`, ptrace `NT_ARM_TLS`, and libthread_db proc-service callbacks.
- Risks/study notes: compat siginfo translation is layout-sensitive and manually field-mapped; any kernel/userspace ABI mismatch would surface here. Resume logic separately clears BP and WP dirty masks only after successful `aarch64_linux_set_debug_regs` calls.
- Study notes: `aarch64_tls_register_count` infers support by short `iovec` reads, so caller logic should treat it as capability discovery rather than a hard architectural constant.
