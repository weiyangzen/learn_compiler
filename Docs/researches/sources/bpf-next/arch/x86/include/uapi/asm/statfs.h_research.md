# Research: sources/bpf-next/arch/x86/include/uapi/asm/statfs.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/statfs.h`
Purpose: x86 override for compat `statfs64` packing before using generic definitions. Important symbols: `ARCH_PACK_COMPAT_STATFS64`. Dependencies/integration: affects compat ABI layout on x86. Risks/study notes: packed/aligned(4) is explicitly required because x86_64 ABI would otherwise add end padding.
