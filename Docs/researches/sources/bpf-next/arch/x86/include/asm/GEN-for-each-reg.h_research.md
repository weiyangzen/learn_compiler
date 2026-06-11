# Research: sources/bpf-next/arch/x86/include/asm/GEN-for-each-reg.h

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/include/asm/GEN-for-each-reg.h`
- Purpose: macro-expansion helper listing general-purpose registers in machine order.
- Important symbols/config: `GEN(...)` invocations differ for `CONFIG_64BIT` vs 32-bit builds.
- Dependencies/integration: meant to be included by other macro-generating headers/source.
- Risks/study notes: the comment is important: consumers rely on this exact order.
