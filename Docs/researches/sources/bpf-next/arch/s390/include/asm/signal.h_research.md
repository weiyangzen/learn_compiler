# Research: sources/bpf-next/arch/s390/include/asm/signal.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/asm/signal.h`
Kernel-private signal glue that reuses the UAPI signal definitions and binds `_NSIG*` sizing to `asm/sigcontext.h`. It defines kernel `sigset_t`/`old_sigset_t` and advertises `__ARCH_HAS_SA_RESTORER`; the important integration detail is that signal-set sizing is derived from sigcontext, not independently chosen.
