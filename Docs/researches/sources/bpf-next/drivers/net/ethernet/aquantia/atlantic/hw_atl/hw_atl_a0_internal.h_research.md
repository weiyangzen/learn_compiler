# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_a0_internal.h

Source group: `group-002392-d5ff1b573a81`
Grouped report: `Docs/researches/groups/group-002392-d5ff1b573a81_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl/hw_atl_a0_internal.h`
- Purpose: A0-specific constants for queue counts, descriptor formats, limits, IRQ numbers, RSS table geometry, and firmware expectations.
- Important symbols/config: MTU and ring constants, TXD/RXD bit masks, `HW_ATL_A0_TC_MAX`, `HW_ATL_A0_RSS_MAX`, descriptor minimum/maximum counts, expected FW version.
- Dependencies/integration: used by the A0 backend to encode descriptors and program hardware registers.
- Risks/study notes: these constants are effectively ABI for A0 descriptor handling; compare them directly with the B0 internal header to understand feature expansion and changed semantics.
