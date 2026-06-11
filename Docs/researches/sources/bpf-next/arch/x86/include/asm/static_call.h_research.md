# Research: sources/bpf-next/arch/x86/include/asm/static_call.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/static_call.h`
- x86 static-call trampoline definition and early-update support. Emits special `.static_call.text` trampolines with recognizable signatures and provides `static_call_update_early()`.
- Integration is objtool/static-call patching and text rewriting. Risks: section placement, 8-byte trampoline format, and `__static_call_fixup()` expectations are all tightly coupled to tooling and early patching order.
