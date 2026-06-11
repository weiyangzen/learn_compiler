# Research: sources/bpf-next/arch/x86/include/uapi/asm/hwcap2.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/hwcap2.h`
Purpose: x86 HWCAP2 bit definitions exported to userspace. Important symbols: `HWCAP2_RING3MWAIT`, `HWCAP2_FSGSBASE`. Dependencies/integration: read from auxiliary vectors or libc CPU capability layers. Risks/study notes: bit meanings reflect kernel policy, not just hardware presence.
