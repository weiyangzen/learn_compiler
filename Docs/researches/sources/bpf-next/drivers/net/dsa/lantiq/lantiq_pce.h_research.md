# Research: sources/bpf-next/drivers/net/dsa/lantiq/lantiq_pce.h

Source group: `group-002366-c80d3bd41f47`
Grouped report: `Docs/researches/groups/group-002366-c80d3bd41f47_research.md`

## `sources/bpf-next/drivers/net/dsa/lantiq/lantiq_pce.h`
- Purpose: embedded parser/PCE microcode image for classic GSWIP hardware.
- Important symbols:
  - Output field enum (`OUT_*`), parser length types (`INSTR`, `IPV6`, `LENACCU`), flag enum (`FLAG_*`), and `MC_ENTRY` packing macro.
  - `gswip_pce_microcode[]` is a static firmware-like instruction table describing Ethernet/VLAN/PPPoE/IPv4/IPv6/IGMP parsing.
- Dependencies/integration:
  - Consumed by `lantiq_gswip.c` through `gswip_hw_info.pce_microcode`, then loaded by `gswip_pce_load_microcode()` in common code.
- Risks:
  - This is effectively hardware microcode encoded as C constants; accidental edits are high-risk and hard to review without datasheet context.
- Study notes:
  - Treat this as data, not normal logic. The main thing to learn is that parser behavior is software-loaded, not fixed in silicon.
