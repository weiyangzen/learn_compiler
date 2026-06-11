# Research: sources/bpf-next/arch/alpha/include/asm/signal.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/signal.h`
Purpose: kernel-side Alpha signal-set and legacy signal-action definitions. Key symbols: `_NSIG=64`, `sigset_t`, `struct osf_sigaction`, `__ARCH_HAS_KA_RESTORER`. Depends on uapi signal definitions and `sigcontext`. Role: bridges Linux and Digital Unix–style signal ABI details. Risks/study: explicitly diverges from some historical libc expectations if userspace mismatches headers.
