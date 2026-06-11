# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_port_common.c

Source group: `group-002647-2daa79931935`
Grouped report: `Docs/researches/groups/group-002647-2daa79931935_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_port_common.c`
- Purpose: main PHY/MAC control plane for Siena via MCDI: PHY discovery, link mode translation, FEC handling, diagnostics, module EEPROM access, MAC programming, MAC stats DMA, and link-change event decoding.
- Important symbols/configuration: `efx_mcdi_get_phy_cfg()`, `efx_siena_mcdi_phy_probe()/remove()/poll()`, `mcdi_to_ethtool_linkset()`, `ethtool_linkset_to_mcdi_cap()`, `ethtool_fec_caps_to_mcdi()`, `mcdi_fec_caps_to_ethtool()`, `efx_siena_mcdi_port_reconfigure()`, `efx_siena_mcdi_set_mac()`, `efx_siena_mcdi_mac_{start,stop,pull,init,fini}_stats()`, `efx_siena_mcdi_process_link_change()`.
- Dependencies: heavy use of MCDI command layouts from `mcdi_pcol.h`, ethtool link/FEC bitmaps, DMA buffer helpers from `nic.c`, and link helpers such as `efx_siena_link_status_changed()` / `efx_siena_link_set_wanted_fc()`.
- Integration role: this file is the operational core behind ethtool link settings, PHY liveness tests, loopback discovery, cable/BIST self-tests, module info reads, and runtime MAC/link reconfiguration.
- Risks: many ABI assumptions are enforced with `BUILD_BUG_ON()` against firmware enum values and loopback constants; FEC translation intentionally approximates ambiguous ethtool semantics; `get_module_eeprom()` fabricates zero-filled pages for missing QSFP pages; stats pull waits on a DMA generation slot with a fixed short retry loop; several RPC paths require minimum `outlen` and fail with `-EIO`/`-EOPNOTSUPP` if firmware is older.
- Study notes: good entry points are `efx_siena_mcdi_phy_probe()` for initialization flow, `efx_siena_mcdi_phy_set_link_ksettings()` for outbound configuration, and `efx_siena_mcdi_process_link_change()` for inbound async updates.
