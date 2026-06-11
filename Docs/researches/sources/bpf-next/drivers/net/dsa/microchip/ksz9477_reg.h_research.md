# Research: sources/bpf-next/drivers/net/dsa/microchip/ksz9477_reg.h

Source group: `group-002367-efcf75f75c42`
Grouped report: `Docs/researches/groups/group-002367-efcf75f75c42_research.md`

## `sources/bpf-next/drivers/net/dsa/microchip/ksz9477_reg.h`
Purpose: hardware register/bitfield definition header for the KSZ9477-family switch core. It is the ABI map for all other source files in this subset.

Important symbols/configuration:
- Global switch control space: chip IDs, reset, interrupt masks/status, global serial/output control, MTU, LUE, MAC control, QM control, VLAN table, ALU, HSR, and PTP blocks.
- Per-port address translation uses `PORT_CTRL_ADDR(port, addr)`, which is the key macro that maps logical port-local offsets into absolute register addresses.
- Port blocks define PHY, SGMII, MAC, MIB, ACL, policing/WRED, shaping, queue management, VLAN membership, and LUE/PTP registers.
- Aliases such as `P_BCAST_STORM_CTRL`, `P_PRIO_CTRL`, `P_MIRROR_CTRL`, `S_MIRROR_CTRL`, `S_FLUSH_TABLE_CTRL` normalize naming across driver code.
- Fixed hardware capacities are encoded here, e.g. `TOTAL_PORT_NUM`, `KSZ9477_COUNTER_NUM`, `ACL_TABLE_LEN`, `PRIO_QUEUES`, `RX_PRIO_QUEUES`, `MAX_TIMESTAMP_EVENT_UNIT`.

Dependencies:
- Uses kernel macros like `BIT`, `GENMASK`; otherwise it is a pure definition header consumed by the family driver code.

Integration role:
- Every register touch in the implementation files depends on these offsets and bitfields; changing this file effectively changes the device ABI the driver targets.
- It also encodes subtle family semantics used by errata handling and feature support, such as SGMII vendor-MII registers, reserved multicast/HSR tables, and ACL register layout.

Risks:
- Dense macro surface means a single wrong bit/offset propagates widely.
- Some definitions represent overloaded or family-dependent behavior; the C code must supply the variant gating correctly.
- Aliases like `SW_FLUSH_DYN_MAC_TABLE` being mapped onto another bit (`SW_FLUSH_MSTP_TABLE`) are easy to misread without the surrounding hardware context.

Study notes:
- Use this header alongside the C files; many functions are simple state machines around these constants.
- The most relevant clusters for this subset are VLAN/ALU/HSR/PTP global registers, per-port MIB/ACL/QM blocks, and the SGMII vendor-MII register set.
