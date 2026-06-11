# Research: sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_mii_rt.h

Source group: `group-002668-e7aa8f12677e`
Grouped report: `Docs/researches/groups/group-002668-e7aa8f12677e_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/icssg/icssg_mii_rt.h`
- Purpose: register and bitfield definition header for the PRUSS MII_RT and MIIG runtime blocks.
- Important symbols: register offsets like `PRUSS_MII_RT_TXCFG0`, `PRUSS_MII_RT_TX_IPG0`, `ICSSG_CFG_OFFSET`, `RGMII_CFG_OFFSET`; bit masks for RX/TX config, frame length limits, MII mode selection, and RGMII speed/duplex/in-band state.
- Dependencies: included by config, MII helper, and main driver files; also declares helper prototypes.
- Integration role: establishes the hardware programming vocabulary used everywhere the driver touches low-level ICSSG link logic.
- Risks: several bit names are revision-specific (`TX_IPG_WIRE_CLK_EN` comment says SR2.0 onwards); the header mixes “set” bits and “status” bits for RGMII, so callers must choose the right ones.
- Study notes: `ICSS_MII0/1` constants drive many slice conditionals; `enum mii_mode` only distinguishes MII vs RGMII, matching current visible driver scope.
