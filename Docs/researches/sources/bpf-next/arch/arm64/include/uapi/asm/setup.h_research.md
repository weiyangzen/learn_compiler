# Research: sources/bpf-next/arch/arm64/include/uapi/asm/setup.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/uapi/asm/setup.h`
Purpose: simple arm64 setup UAPI.

Important symbols/configuration: `COMMAND_LINE_SIZE` is 2048.

Dependencies/integration: bootloaders/tools can use this limit.

Risks/study notes: trivial but ABI-facing.
