# Research: sources/bpf-next/arch/x86/entry/syscall_32.c

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/syscall_32.c`
- Purpose and key symbols: 32-bit syscall dispatch and ABI glue; generated declarations from `syscalls_32.h`, dispatcher `ia32_sys_call`, entry helpers `syscall_32_enter`, `do_syscall_32_irqs_on`, INT80 emulation (`do_int80_emulation`, FRED variant), and fast-path helpers `__do_fast_syscall_32`, `do_fast_syscall_32`, `do_SYSENTER_32`.
- Dependencies, integration, risks, study notes: integrates with entry assembly, ptrace/seccomp/syscall work (`syscall_enter_from_user_mode_work`, `syscall_exit_to_user_mode`), APIC validation for INT80, and vDSO landing-pad state; main risks are compat-mode register conventions (`orig_ax`, `bp`, landing pad IP), `EFAULT` path when fetching arg6 from user stack, and return-path gating for SYSRETL/SYSEXIT.
