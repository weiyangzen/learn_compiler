# Research: sources/bpf-next/arch/powerpc/include/asm/pgtable-masks.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/pgtable-masks.h`
- Purpose: derive generic Linux protection constants from arch-provided `_PAGE_*` primitives.
- Important symbols/config: default `_PAGE_NA/_RO/_RW/...` fallbacks, kernel permission fallbacks, and standard `PAGE_*` user mapping macros.
- Dependencies/integration: included by platform-specific PTE format headers to finish building the common protection-map vocabulary.
- Risks/study notes: this file assumes lower-level headers defined `_PAGE_BASE` and core permission bits correctly; mistakes there propagate silently into all protection constants.
