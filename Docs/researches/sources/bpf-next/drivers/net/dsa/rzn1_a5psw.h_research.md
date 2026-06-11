# Research: sources/bpf-next/drivers/net/dsa/rzn1_a5psw.h

Source group: `group-002375-a3080e43505c`
Grouped report: `Docs/researches/groups/group-002375-a3080e43505c_research.md`

## `sources/bpf-next/drivers/net/dsa/rzn1_a5psw.h`
- Purpose: register map and driver-private definitions for the Renesas A5PSW driver.
- Important symbols/configuration: exhaustive MMIO offsets and bitfields for port enablement, VLAN modes/resources, FDB lookup engine, management tagging, MDIO, port MAC config, and statistics; constants for port count, CPU port, VLAN capacity, MTU/tag overhead; `struct fdb_entry` / `union lk_data` model hardware lookup-table layout; `struct a5psw` stores MMIO base, clocks, MDIO bus, PCS pointers, DSA switch, locks, bridged-port mask, and bridge device.
- Dependencies: kernel clock/platform/OF/PCS/DSA APIs and the C implementation in `rzn1_a5psw.c`.
- Integration role: acts as the hardware ABI description consumed by the driver’s register helpers and lookup-table/VLAN/FDB logic.
- Risks: bitfield-packed `struct fdb_entry` is hardware-layout-sensitive; comments note extra MTU headroom for two VLAN tags plus an 8-byte management tag, so size calculations must stay aligned with hardware tagging behavior.
- Study notes: map the `A5PSW_LK_*`, `A5PSW_VLAN_*`, and `A5PSW_MGMT_*` groups first; most driver logic is straightforward once those subsystems are understood.
