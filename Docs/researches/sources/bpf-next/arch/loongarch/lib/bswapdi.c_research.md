# Research: sources/bpf-next/arch/loongarch/lib/bswapdi.c

Source group: `group-000751-960c5461c459`
Grouped report: `Docs/researches/groups/group-000751-960c5461c459_research.md`

## `sources/bpf-next/arch/loongarch/lib/bswapdi.c`
- Purpose: provides `__bswapdi2`, the 64-bit byte-swap compiler helper.
- Important symbols: exported `__bswapdi2`, marked `notrace`, implemented via `___constant_swab64`.
- Dependencies/integration: used when the compiler needs a runtime helper instead of emitting inline byte-swap instructions.
- Risks/study notes: simple wrapper, but symbol name/export must match compiler ABI expectations exactly.
