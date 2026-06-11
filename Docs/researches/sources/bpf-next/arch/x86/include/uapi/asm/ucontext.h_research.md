# Research: sources/bpf-next/arch/x86/include/uapi/asm/ucontext.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/ucontext.h`
Purpose: x86 ucontext flags for signal frame extensions and strict SS restoration behavior. Important symbols: `UC_FP_XSTATE`, `UC_SIGCONTEXT_SS`, `UC_STRICT_RESTORE_SS`. Dependencies/integration: supplements `asm-generic/ucontext.h` and pairs with `sigcontext.h` semantics. Risks/study notes: comments describe nuanced compatibility behavior for 64-bit signal return from segmented contexts.
