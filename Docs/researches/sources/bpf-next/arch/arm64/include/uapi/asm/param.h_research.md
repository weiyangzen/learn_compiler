# Research: sources/bpf-next/arch/arm64/include/uapi/asm/param.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/uapi/asm/param.h`
Purpose: arm64 basic system parameters.

Important symbols/configuration: `EXEC_PAGESIZE` fixed at 65536 plus generic params.

Dependencies/integration: visible to userspace headers and tools relying on execution-page assumptions.

Risks/study notes: notable because it advertises 64K exec page size even though runtime kernel page size may vary elsewhere in the ecosystem.
