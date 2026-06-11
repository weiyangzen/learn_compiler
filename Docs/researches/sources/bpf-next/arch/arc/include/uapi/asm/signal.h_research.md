# Research: sources/bpf-next/arch/arc/include/uapi/asm/signal.h

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/include/uapi/asm/signal.h`
ARC UAPI signal header adds one architecture-specific user ABI flag, `SA_RESTORER`, then defers the rest to `<asm-generic/signal.h>`. The comment explains its purpose: let libc supply a user-mode sigreturn stub so the kernel avoids synthesizing executable trampolines on the user stack. Integration-wise this is consumed by ARC signal delivery code and libc ABI. Risk: `SA_RESTORER` value is ABI-visible and must stay stable across toolchains/libcs and kernel signal handling.
