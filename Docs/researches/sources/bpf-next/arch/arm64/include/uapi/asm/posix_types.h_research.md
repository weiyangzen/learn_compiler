# Research: sources/bpf-next/arch/arm64/include/uapi/asm/posix_types.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/uapi/asm/posix_types.h`
Purpose: arm64 legacy POSIX type glue.

Important symbols/configuration: defines old 16-bit UID/GID kernel types, then includes generic posix types.

Dependencies/integration: supports old ABI structures.

Risks/study notes: compatibility-only but externally visible.
