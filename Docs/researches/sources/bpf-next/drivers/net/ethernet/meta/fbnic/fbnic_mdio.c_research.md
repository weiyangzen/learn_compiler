# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_mdio.c

Source group: `group-002586-cac561405554`
Grouped report: `Docs/researches/groups/group-002586-cac561405554_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_mdio.c`
- Purpose: creates a synthetic Clause 45 MDIO bus exposing PMA/PMD and PCS views backed by MMIO registers rather than a discrete MDIO-attached PHY.
- Important symbols/config: `fbnic_mdio_read_pmd()` fabricates PMD identity/status and lane detect based on `fbd->pmd_state` and `fbn->aui`; `fbnic_mdio_read_pcs()/write_pcs()` remap the Synopsys vendor page bit (`DW_VENDOR`) onto the device-specific bit (`FBNIC_PCS_VENDOR`).
- Dependencies/integration: uses Linux `mii_bus` APIs, `pcs-xpcs.h` IDs, `fbnic_rd32/fbnic_wr32`, and `fbnic_netdev` private state; `fbnic_mdiobus_create()` is called during PCI probe before phylink creation.
- Risks/study notes: PMD writes are effectively no-ops beyond debug logging; PCS writes reject reserved registers and out-of-range addresses, so feature support is intentionally narrow.
