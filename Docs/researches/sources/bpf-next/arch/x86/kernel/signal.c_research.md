# Research: sources/bpf-next/arch/x86/kernel/signal.c

Source group: `group-000932-e2e6afcdab61`
Grouped report: `Docs/researches/groups/group-000932-e2e6afcdab61_research.md`

## `sources/bpf-next/arch/x86/kernel/signal.c`
- Purpose: architecture-common x86 signal delivery/restart flow and signal-frame sizing, delegating actual frame layout to 32-bit/x32/64-bit helpers.
- Important symbols/config: `get_sigframe()`, `handle_signal()`, `arch_do_signal_or_restart()`, `max_frame_size`, `fpu_default_state_size`; dynamic altstack validation under `CONFIG_DYNAMIC_SIGFRAME`.
- Dependencies: FPU signal-state save/restore, PKRU handling, altstack helpers, restartable sequences (`rseq_signal_deliver()`), ABI selection flags (`SA_IA32_ABI`, `SA_X32_ABI`).
- Integration role: central dispatcher that computes stack placement, saves FP state, handles syscall restart semantics, and feeds `signal_32.c` / `signal_64.c`.
- Risks/study notes: altstack overflow intentionally returns bogus address to force SIGSEGV; PKRU is temporarily cleared so alternate stacks protected by pkeys remain writable; `max_frame_size` is a user-visible contract for stack sizing.
