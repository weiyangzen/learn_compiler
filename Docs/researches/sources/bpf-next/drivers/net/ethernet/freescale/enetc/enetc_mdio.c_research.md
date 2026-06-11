# Research: sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_mdio.c

Source group: `group-002453-a998e19a65d5`
Grouped report: `Docs/researches/groups/group-002453-a998e19a65d5_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc_mdio.c`
- Purpose: low-level clause 22/clause 45 MDIO accessors for ENETC external/internal MDIO blocks plus a minimal `enetc_hw` allocator.
- Important symbols/configuration: MDIO register offsets are local to this file; `ENETC_EMDIO_CFG` encodes hold, clock divider, and negative-edge behavior; `enetc_mdio_read/write_c22/c45()` serialize operations by polling `MDIO_CFG_BSY`; `enetc_hw_alloc()` allocates a hardware wrapper with only `port` initialized.
- Dependencies/integration: uses `enetc_port_rd_mdio()`/`enetc_port_wr_mdio()` from `enetc_hw.h`, which embed the LS1028A erratum locking scheme; bus setup is done by `enetc_pf_common.c` and `enetc_pci_mdio.c`.
- Risks/study notes: reads return `0xffff` on MDIO read error rather than a negative errno; timing constants are fixed in the file; only `hw->port` is required here, so callers must not assume `reg/global` are valid on objects created by `enetc_hw_alloc()`.
