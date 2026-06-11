# Research: sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_mdio.c

Source group: `group-002663-b67ef3af96f5`
Grouped report: `Docs/researches/groups/group-002663-b67ef3af96f5_research.md`

## `sources/bpf-next/drivers/net/ethernet/sunplus/spl2sw_mdio.c`
Implements a custom MDIO bus by temporarily rewriting `L2SW_MAC_FORCE_MODE`, issuing commands through PHY control registers, and registering an OF-backed `mii_bus`. Integration is straightforward with phylib, but the transaction temporarily changes `ext_phy0_addr` outside the polling window and depends on command/status bit values matching (`READ_CMD=0x02`, `WRITE_CMD=0x01` vs ready bits), so serialized access is essential.
