# Research: sources/bpf-next/arch/x86/include/asm/string.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/string.h`
- Thin selector for `string_32.h` vs `string_64.h`, plus always-inline `rep movsb`/`rep stosb` helpers `__inline_memcpy()` and `__inline_memset()`.
- Integration is arch string primitive exposure. Risk: inline asm helpers provide raw semantics and may bypass richer fortify/instrumentation decisions in some call paths.
