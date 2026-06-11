# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_vlan.h

Source group: `group-002657-75d50c53d59c`
Grouped report: `Docs/researches/groups/group-002657-75d50c53d59c_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_vlan.h`
- Purpose: VLAN register definitions, bitfields, public op declarations, and hardware-capacity helper prototype.
- Important symbols: register offsets (`VLAN_TAG`, `VLAN_TAG_DATA`, `VLAN_HASH_TABLE`, `VLAN_INCL`, `HW_FEATURE3`) and control/data masks such as `VLAN_TAG_CTRL_EVLS_MASK`, `VLAN_TAG_DATA_VEN`, `VLAN_VTHM`.
- Dependencies: `linux/bitfield.h` and `dwxgmac2.h`.
- Integration role: provides the constants consumed by `stmmac_vlan.c` and other MAC-generation code.
- Study note: the header separates “MAC VLAN” register bits from “MAC VLAN Tag Control” bits, which matters because both live in the same register space but drive different modes.
