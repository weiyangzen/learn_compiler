# Research: sources/bpf-next/arch/s390/kernel/signal.c

Source group: `group-000869-2e0364a52806`
Grouped report: `Docs/researches/groups/group-000869-2e0364a52806_research.md`

## `sources/bpf-next/arch/s390/kernel/signal.c`
Purpose: implements s390 signal delivery and return, including old and real-time frame layouts, register save/restore, altstack handling, and syscall-restart semantics.

- The file defines explicit user-stack layouts for `struct sigframe` and `struct rt_sigframe`, including `_sigregs`, optional vector register extensions, and in-frame return trampolines or VDSO restorer targets.
- `store_sigregs()`/`load_sigregs()` synchronize access registers and user FPU state with thread storage; `save_sigregs*` and `restore_sigregs*` copy GPR/PSW/ACR/FP/vector state between kernel and user frames.
- `sigreturn` and `rt_sigreturn` restore blocked signals, altstack state, regs, and vector state, then resume with the saved user return value in `gprs[2]`; bad frames force `SIGSEGV`.
- `get_sigframe()` chooses the normal or alternate signal stack and enforces aligned growth plus overflow rejection on signal-stack nesting.
- `setup_frame()` and `setup_rt_frame()` build user-visible frames, install restorer addresses (`SA_RESTORER` or VDSO), sanitize PSW addressing mode/ASC bits, and pass signal arguments in s390 calling-convention registers.
- `arch_do_signal_or_restart()` integrates with generic signal dequeueing and restart logic, translating `-ERESTART*` cases either into `-EINTR`, PSW rewind, or `restart_syscall` trampoline usage.
- Risks: user ABI compatibility is strict here; PSW sanitization and RI handling are security/correctness sensitive, and frame-size calculations depend on optional vector support.
