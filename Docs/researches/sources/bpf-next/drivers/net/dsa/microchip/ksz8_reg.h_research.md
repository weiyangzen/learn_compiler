# Research: sources/bpf-next/drivers/net/dsa/microchip/ksz8_reg.h

Source group: `group-002366-c80d3bd41f47`
Grouped report: `Docs/researches/groups/group-002366-c80d3bd41f47_research.md`

## `sources/bpf-next/drivers/net/dsa/microchip/ksz8_reg.h`
- Purpose: central register/bitfield definition header for KSZ8xxx devices, with KSZ8795 as the baseline plus family-specific extensions.
- Important symbols:
  - Global and per-port control/status registers, MIB table constants, indirect-table selectors, VLAN/MAC table masks, PHY emulation register IDs, rate limiting, mirror, PME, ACL, and KSZ8463-specific registers.
  - Common aliases at the end (`P_BCAST_STORM_CTRL`, `S_FLUSH_TABLE_CTRL`, etc.) normalize family code in `ksz8.c`.
  - Counter size/overflow constants and static/dynamic table limits (`FID_ENTRIES`, `KSZ8_DYN_MAC_ENTRIES`).
- Dependencies/integration:
  - Heavily used by `ksz8.c`.
- Risks:
  - Some macros intentionally describe mismatched read/write layouts or family differences; reading the raw names without file comments can be misleading.
  - There is at least one suspicious self-referential-looking macro: `TABLE_LINK_MD` uses `TABLE_LINK_MD` in its own definition spelling, so this area deserves extra scrutiny when editing.
- Study notes:
  - This header is the hardware map for KSZ8 work; pair it with `ksz8.c` comments when interpreting translated MIIM behavior.
