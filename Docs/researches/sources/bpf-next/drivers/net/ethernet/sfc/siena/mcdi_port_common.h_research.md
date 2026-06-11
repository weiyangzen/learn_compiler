# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_port_common.h

Source group: `group-002647-2daa79931935`
Grouped report: `Docs/researches/groups/group-002647-2daa79931935_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_port_common.h`
- Purpose: shared declarations for Siena MCDI PHY/MAC control code.
- Important symbols: `struct efx_mcdi_phy_data` caches firmware PHY metadata (`flags`, `type`, `supported_cap`, `media`, `mmd_mask`, `forced_cap`, etc.), plus prototypes for PHY, FEC, module EEPROM, MAC, and reconfiguration helpers.
- Dependencies: `net_driver.h`, `mcdi.h`, and `mcdi_pcol.h`.
- Integration role: common contract between port code, ethtool plumbing, and other driver subsystems needing PHY/MAC services.
- Risks/study notes: `forced_cap` is the local cache for non-autoneg link programming, so callers must keep it consistent with `link_advertising` and `fec_config`.
