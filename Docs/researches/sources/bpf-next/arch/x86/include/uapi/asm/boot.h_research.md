# Research: sources/bpf-next/arch/x86/include/uapi/asm/boot.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/boot.h`
Purpose: exposes boot-time VGA mode constants. Important symbols: `NORMAL_VGA`, `EXTENDED_VGA`, `ASK_VGA`. Dependencies/integration: boot protocol/userspace tooling can use these sentinel values in setup structures. Risks/study notes: simple UAPI constants; semantics live elsewhere.
