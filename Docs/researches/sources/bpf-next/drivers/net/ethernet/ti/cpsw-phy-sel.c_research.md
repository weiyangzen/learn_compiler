# Research: sources/bpf-next/drivers/net/ethernet/ti/cpsw-phy-sel.c

Source group: `group-002665-50a5d90eb45c`
Grouped report: `Docs/researches/groups/group-002665-50a5d90eb45c_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw-phy-sel.c`
- Purpose: helper platform driver that programs TI CPSW GMII/RMII/RGMII mode-selection registers based on PHY interface mode.
- Important symbols/config:
  `cpsw_gmii_sel_am3352()` and `cpsw_gmii_sel_dra7xx()` encode SoC-specific register layouts and mode bits.
  `cpsw_phy_sel()` is the exported entry point; it locates the companion `cpsw-phy-sel` platform device via phandle/child node and invokes the SoC-specific callback.
  Probe maps the `gmii-sel` register and reads `rmii-clock-ext`.
- Dependencies/integration:
  Depends on a separate DT-described helper device and uses `bus_find_device()` against `platform_bus_type`.
  Exported for use by CPSW drivers that need to switch PHY interface wiring at runtime/probe time.
- Risks:
  The exported helper reuses the `dev` variable for both caller and found device; error reporting after a failed `bus_find_device()` uses that same variable, which is slightly awkward to reason about.
  Unsupported PHY modes default to MII with warnings; that is permissive but could mask DT mistakes.
- Study notes:
  This is platform glue, not datapath code. The key thing to retain is that TI CPSW sometimes needs an auxiliary driver to program PHY-mode muxing outside the main MAC driver.
