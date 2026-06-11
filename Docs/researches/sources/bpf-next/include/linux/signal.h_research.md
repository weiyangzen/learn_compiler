# Research: sources/bpf-next/include/linux/signal.h

Source group: `group-003811-ff700a36cf12`
Grouped report: `Docs/researches/groups/group-003811-ff700a36cf12_research.md`

## `sources/bpf-next/include/linux/signal.h`
- Purpose: core in-kernel signal manipulation helpers, sigset operations, siginfo copy helpers, signal classification masks, and exported signal-delivery APIs.
- Important symbols: `copy_siginfo*()`, `sigaddset`/`sigdelset`/`sigismember`, bulk sigset ops (`sigorsets`, `sigandsets`, `signotset`, etc.), `init_sigpending()`, `valid_signal()`, signal default-action masks (`SIG_KERNEL_*`), `sig_fatal()`, and delivery APIs like `do_send_sig_info()` / `get_signal()`.
- Dependencies/configuration: depends on `signal_types.h`; some behavior varies with arch hooks such as `__HAVE_ARCH_SIG_BITOPS`, `__HAVE_ARCH_SIG_SETOPS`, `arch_untagged_si_addr`, `CONFIG_DYNAMIC_SIGFRAME`, and `CONFIG_PROC_FS`.
- Integration role: shared substrate for task signal state, delivery, kernel-thread signal policies, altstack save/restore, and proc/debug rendering.
- Risks: many helpers assume signal numbers are 1-based and valid; mask macros only directly target non-RT or small-RT ranges as documented; default-action classification is subtle and central to kernel signal semantics.
- Study notes: this header is mostly inline policy and bitset machinery; the long comment block is effectively the behavioral spec for default actions and job-control interactions.
