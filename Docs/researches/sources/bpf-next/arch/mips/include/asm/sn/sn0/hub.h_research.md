# Research: sources/bpf-next/arch/mips/include/asm/sn/sn0/hub.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sn/sn0/hub.h`
- Purpose: top-level SN0 hub include that aggregates PI/MD/IO/NI register headers and exposes chip IDs/revisions plus `get_nasid()`.
- Important symbols: `HUB_PASSWORD`, revision constants, `GET_NASID_ASM`, and inline `get_nasid()` built from `NI_STATUS_REV_ID`.
- Integration: the standard entry point for hub register programming on SN0.
- Risks/study notes: everything here assumes the included `LOCAL_HUB_L` stack is valid. `get_nasid()` is cheap but hardware-backed, so it is only meaningful after hub MMIO access is live.
