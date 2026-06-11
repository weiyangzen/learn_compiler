# Research: sources/bpf-next/arch/powerpc/include/asm/head-64.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/head-64.h`
- Purpose: assembler macros for 64-bit early boot section layout, especially fixed-location head sections and exception vectors.
- Important symbols: section helpers `define_ftsec`, `OPEN_FIXED_SECTION`, `OPEN_TEXT_SECTION`, `ZERO_FIXED_SECTION`, `FIXED_SECTION_ENTRY_BEGIN[_LOCATION]`, `FIXED_SECTION_ENTRY_END_LOCATION`, `DEFINE_FIXED_SYMBOL`, `ABS_ADDR`.
- Dependencies/integration: depends on linker script coordination and `arch/powerpc/kernel/vmlinux.lds.S`; optional `CONFIG_LD_HEAD_STUB_CATCH` creates a stub-catching section before `.text`.
- Risks/study notes: location math is enforced at assembly time with `.error`/`.abort`; this header is highly sensitive to linker-inserted stubs and exact section sizes.
