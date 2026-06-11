# Research: sources/bpf-next/arch/mips/include/asm/compat-signal.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/include/asm/compat-signal.h`
Purpose: helpers converting between native and compat signal-set layouts. Key symbols: `__copy_conv_sigset_to_user()`, `__copy_conv_sigset_from_user()`. Dependencies/integration: uses `put_compat_sigset()` / `get_compat_sigset()` and compile-time size assertions. Study note: assumes `_NSIG_WORDS == 2`.
