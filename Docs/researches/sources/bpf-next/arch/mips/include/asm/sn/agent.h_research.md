# Research: sources/bpf-next/arch/mips/include/asm/sn/agent.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sn/agent.h`
- Purpose: SGI SN hub/NIC access helpers layered over remote hub register addressing.
- Important symbols: `HUB_NIC_ADDR`, `SET_HUB_NIC`, `GET_HUB_NIC`, and “my CPU” wrappers.
- Integration: tiny convenience layer for reading/writing hub NIC/microlan state based on CPU-to-node mapping.
- Risks/study notes: macro bodies use `HUB_S/HUB_L`, but those accessors are not defined in this file; callers rely on the included hub headers to provide them. IP27-only address macro gating means this is not uniform across all SN variants.
