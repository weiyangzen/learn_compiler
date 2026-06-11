# Research: sources/bpf-next/include/uapi/asm-generic/ucontext.h

Source group: `group-003861-d2fcad428693`
Grouped report: `Docs/researches/groups/group-003861-d2fcad428693_research.md`

## `sources/bpf-next/include/uapi/asm-generic/ucontext.h`
Purpose: generic `ucontext` layout used for signal frame and user-context restoration APIs.

- Important symbols/config: `struct ucontext` with `uc_flags`, `uc_link`, `uc_stack`, `uc_mcontext`, `uc_sigmask`.
- Dependencies: implicit external definitions of `stack_t`, `struct sigcontext`, `sigset_t`; not provided here.
- Integration role: glues signal-stack state, machine context, and signal mask into the userspace context ABI used by signal handlers and context-switching facilities.
- Risks: depends on include order / surrounding arch headers for missing type definitions. `uc_sigmask` is intentionally last for extensibility.
- Study notes: this header is only the generic shell; arch-specific `sigcontext` supplies the CPU register payload.
