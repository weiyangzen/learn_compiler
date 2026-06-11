# Research: sources/bpf-next/arch/x86/include/asm/shstk.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/shstk.h`
- x86 user shadow-stack interface. Defines `thread_shstk` and exposes allocation, signal-setup, push/pop, feature-reset, and `prctl` helpers under `CONFIG_X86_USER_SHADOW_STACK`, with stub fallbacks otherwise.
- Integration touches task lifecycle, signal delivery, and CET feature control. Risk is config-dependent API shape and error behavior (`-EINVAL`, `-ENOTSUPP`) that callers must handle.
