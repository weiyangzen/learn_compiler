# Research: sources/bpf-next/arch/mips/kernel/signal.c

Source group: `group-000789-40a9e770d821`
Grouped report: `Docs/researches/groups/group-000789-40a9e770d821_research.md`

## `sources/bpf-next/arch/mips/kernel/signal.c`
- Purpose: core MIPS signal delivery/return path for the native ABI, including sigframe layout, register save/restore, FP/MSA context handling, syscall restart rewriting, and resume-to-userspace dispatch.
- Important symbols: `struct sigframe`, `struct rt_sigframe`, `protected_save_fp_context()`, `protected_restore_fp_context()`, `setup_sigcontext()`, `restore_sigcontext()`, `get_sigframe()`, `handle_signal()`, `do_signal()`, `do_notify_resume()`, global `struct mips_abi mips_abi`, and `signal_setup()` selecting `save_fp_context`/`restore_fp_context`.
- Configuration-sensitive behavior: `CONFIG_MIPS_FP_SUPPORT` gates FP save/restore; `CONFIG_CPU_HAS_MSA` adds extensible `uc_extcontext` save/restore with `MSA_EXTCONTEXT_MAGIC`; `CONFIG_TRAD_SIGNALS` enables legacy `sigaction`, `sigsuspend`, `sigreturn`; `CONFIG_SMP` changes FP context function selection; `CONFIG_EVA` forces kernel-side FP copying paths.
- Dependencies/integration: relies on `signal-common.h`, `struct mips_abi`, VDSO offsets (`vdso_image`), FPU/MSA helpers, restart error conventions (`ERESTART*`), `rseq_signal_deliver()`, altstack helpers, and low-level exit path via inline jump to `syscall_exit`.
- Risks: user-memory touching loops retry after probing sigcontext fields, so malformed user frames can still terminate with `SIGSEGV`; extended-context parsing must respect `magic/size` exactly; FP ownership/preemption logic is delicate around live hardware state; frame size and alignment differ with cache-line and ABI rules.
- Study notes: this is the anchor file for signal semantics across MIPS ABIs; the other signal files mainly adapt frame layout and compat types around these helpers.
