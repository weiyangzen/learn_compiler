# Research: sources/bpf-next/arch/um/include/asm/Kbuild

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/include/asm/Kbuild`
- Purpose: declares which UML `asm/` headers are thin wrappers over asm-generic headers.
- Important symbols: `generic-y += ...`.
- Dependencies/integration: consumed by Kbuild to generate/export architecture headers.
- Risks/study notes: this file is purely build metadata; missing entries change installed header layout rather than runtime behavior.
