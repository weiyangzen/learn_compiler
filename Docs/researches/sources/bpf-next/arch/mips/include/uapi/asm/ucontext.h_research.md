# Research: sources/bpf-next/arch/mips/include/uapi/asm/ucontext.h

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/ucontext.h`
- Purpose: defines MIPS `ucontext` plus extensible signal-context payload format.
- Important symbols: `struct extcontext`, `struct msa_extcontext`, `MSA_EXTCONTEXT_MAGIC`, `END_EXTCONTEXT_MAGIC`, `struct ucontext`.
- Dependencies/integration: integrates signal delivery ABI with `stack_t`, `sigcontext`, `sigset_t`; extended contexts are appended after base `ucontext`.
- Risks/study notes: the extensible `magic`/`size` scheme is forward-compatibility infrastructure; parsing must walk variable-sized records safely.
