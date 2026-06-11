# Research: sources/bpf-next/arch/arm64/include/uapi/asm/statfs.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/uapi/asm/statfs.h`
Purpose: arm64 `statfs64` packing policy.

Important symbols/configuration: `ARCH_PACK_COMPAT_STATFS64` is `__attribute__((packed,aligned(4)))`, then generic statfs definitions.

Dependencies/integration: compat ABI layout control.

Risks/study notes: structure packing/alignment is externally visible and easy to break accidentally.
