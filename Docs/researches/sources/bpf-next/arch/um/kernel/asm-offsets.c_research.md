# Research: sources/bpf-next/arch/um/kernel/asm-offsets.c

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/kernel/asm-offsets.c`
- Purpose: generates numeric constants exported into `generated/asm-offsets.h`.
- Important symbols: `DEFINE(...)` calls for page sizes, GFP values, TLS/GDT info, seccomp arch ID, hostfs attrs, and alt/extable sizes.
- Dependencies/integration: consumed by both kernel C and user-side shared headers like `as-layout.h` and `um_malloc.h`.
- Risks/study notes: offsets/constants here are part of the cross-boundary ABI between generated headers and low-level UML code.
