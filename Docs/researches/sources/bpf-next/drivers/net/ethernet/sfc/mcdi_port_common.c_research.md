# Research: sources/bpf-next/drivers/net/ethernet/sfc/mcdi_port_common.c

Source group: `group-002643-55f4e3b91be3`
Grouped report: `Docs/researches/groups/group-002643-55f4e3b91be3_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_port_common.c`
- Purpose: main MCDI PHY/MAC control implementation. It covers PHY config fetch, link-mode translation between MCDI and ethtool, loopback discovery, FEC conversion, module EEPROM access, BIST/self-test, MAC/MTU programming, MAC stats DMA setup, and link-change event decoding.
- Important symbols/configuration: `struct efx_mcdi_phy_data` is populated by `efx_mcdi_get_phy_cfg()`; `mcdi_to_ethtool_linkset()` and `ethtool_linkset_to_mcdi_cap()` encode protocol/ABI mapping; `ethtool_fec_caps_to_mcdi()` and `mcdi_fec_caps_to_ethtool()` define explicit FEC semantics; multiple `BUILD_BUG_ON()` blocks lock enum identity between driver loopback modes and firmware MCDI values.
- Dependencies/integration/risk/study: depends heavily on `mcdi.h`/`mcdi_pcol.h`, ethtool APIs, `efx_nic_alloc_buffer()`, and core link-state fields in `struct efx_nic`. Key risks are protocol-version assumptions (`GET_LINK_OUT_V2_LEN`, EEPROM page behaviors, supported cap bit meanings), lossy ethtool<->MCDI mappings, and error paths that silently fall back to partial state. Study this file as the port-control center of the driver.
