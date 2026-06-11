# Research: sources/bpf-next/drivers/net/phy/adin.c

Source group: `group-002692-70331273f5bb`
Grouped report: `Docs/researches/groups/group-002692-70331273f5bb_research.md`

## `sources/bpf-next/drivers/net/phy/adin.c`
- Purpose: C22-based driver for ADIN1200/ADIN1300 industrial PHYs, covering interface-mode setup, ethtool tunables, interrupts, vendor-MMD translation, stats, and cable test support.
- Important symbols: large vendor register map; `adin_rgmii_delays` and `adin_rmii_fifo_depths` convert DT properties into register values; `adin_clause45_mmd_map` emulates selected C45 MMD accesses over the ADIN1300 extended C22 window; `adin_priv` stores accumulated HW counters.
- Dependencies/integration: built under `CONFIG_ADIN_PHY`, plugged into phylib via `module_phy_driver(adin_driver)`, depends heavily on phylib helpers (`genphy_*`, `phy_*_mmd`) and firmware-independent DT properties such as `adi,rx-internal-delay-ps`, `adi,phy-output-clock`, and `adi,low-cmode-impedance`.
- Risks/study notes: `adin_get_stat()` accumulates raw register reads into software totals, so understanding whether each hardware counter is latched, clear-on-read, or monotonic matters. The C45-over-C22 translation table is intentionally partial; unsupported MMD/register pairs fail hard with `-EINVAL`.
