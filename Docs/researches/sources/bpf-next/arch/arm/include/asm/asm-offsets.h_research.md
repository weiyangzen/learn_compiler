# Research: sources/bpf-next/arch/arm/include/asm/asm-offsets.h

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/include/asm/asm-offsets.h`
Purpose: Thin include wrapper around generated ASM offsets.

Important symbols/configuration: `#include <generated/asm-offsets.h>` only.

Dependencies/integration: Lets assembly sources include generated struct/layout offsets via the stable ARM asm path.

Risks/study notes: Pure indirection; generation happens elsewhere.
