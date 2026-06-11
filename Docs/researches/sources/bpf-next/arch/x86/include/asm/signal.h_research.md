# Research: sources/bpf-next/arch/x86/include/asm/signal.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/signal.h`
- x86 signal-set and ABI flag header. Defines `_NSIG`, arch word sizing, `sigset_t`, private `SA_IA32_ABI`/`SA_X32_ABI`, and optimized 32-bit inline bitops for signal sets.
- Integration is low-level signal mask handling and signal-frame ABI tagging. Risk: 32-bit inline asm bitops bypass generic code and depend on exact word sizing; compat ABI flags are kernel-internal but frame-significant.
