# Research: sources/bpf-next/arch/x86/kernel/process.c

Source group: `group-000931-b7b7fbdb50d4`
Grouped report: `Docs/researches/groups/group-000931-b7b7fbdb50d4_research.md`

## `sources/bpf-next/arch/x86/kernel/process.c`
- Purpose: shared x86 process/thread lifecycle and context-switch support: task duplication, fork frame setup, idle selection, speculation/TSC/CPUID controls, I/O bitmap updates, CPU stop path, and `arch_prctl` dispatch.
- Important symbols/config: `arch_dup_task_struct()`, `copy_thread()`, `ret_from_fork()`, `flush_thread()`, `disable_TSC()/enable_TSC()`, `set_cpuid_mode()`, `arch_setup_new_exec()`, `native_tss_update_io_bitmap()`, `__switch_to_xtra()`, `select_idle_routine()`, `stop_this_cpu()`, `arch_prctl`. Large config surface: `CONFIG_X86_IOPL_IOPERM`, `CONFIG_SMP`, `CONFIG_X86_64`, `CONFIG_XEN`, `CONFIG_ADDRESS_MASKING`, `CONFIG_GENERIC_CLOCKEVENTS_BROADCAST_IDLE`.
- Dependencies/integration: touches FPU/shadow-stack/PKRU state, thread flags, CR4 toggling, SPEC_CTRL/AMD SSBD MSRs, TLS/FSGS saved by arch-specific files, idle static call `x86_idle`, APIC shutdown, and user ABI syscalls/prctls.
- Risks: context-switch side effects are scattered across TIF bits; speculation mitigation code is MSR- and topology-sensitive, especially AMD shared-core SSBD state. `copy_thread()` must keep fork ABI, kernel-thread ABI, and user-thread ABI distinct.
- Study notes: split mentally into thread creation, per-thread permission toggles, context-switch extras, and idle/reboot-stop mechanics.
