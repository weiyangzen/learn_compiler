# Research: sources/bpf-next/drivers/net/dsa/lantiq/mxl-gsw1xx.c

Source group: `group-002366-c80d3bd41f47`
Grouped report: `Docs/researches/groups/group-002366-c80d3bd41f47_research.md`

## `sources/bpf-next/drivers/net/dsa/lantiq/mxl-gsw1xx.c`
- Purpose: MDIO/SMDIO front-end and SerDes PCS implementation for standalone MaxLinear GSW1xx switches.
- Important symbols:
  - `struct gsw1xx_priv` embeds `struct gswip_priv` and adds SMDIO paging state, extra regmaps (`sgmii`, `gpio`, `clk`, `shell`), a phylink PCS, delayed work, and TBI mode tracking.
  - `gsw1xx_config_smdio_badr()` pages the switch’s SMDIO base address window.
  - Custom regmap bus wraps SMDIO MDIO transactions with nested `mdio_lock`.
  - PCS ops implement enable/disable, state read, reset, configuration for SGMII/1000Base-X/2500Base-X, AN restart workaround, and forced link-up.
  - Hardware data tables (`gsw12x_data`, `gsw140_data`, `gsw141_data`, `gsw150_data`) adapt the common GSWIP layer to different standalone products.
- Dependencies/integration:
  - Reuses `gswip_probe_common()` and the shared GSWIP DSA logic.
  - Uses `mxl-gsw1xx.h` and `mxl-gsw1xx_pce.h` for standalone-register definitions and updated parser microcode.
  - DT match chooses `gswip_hw_info`; probe validates shell manufacturer/part IDs before common registration.
- Risks:
  - PCS reset/configuration is delicate: shell reset, PHY polarity, NCO clock selection, and delayed `RANEG` clearing all encode hardware errata/workarounds.
  - `gsw1xx_rmii_slew_rate()` multiplies a bitmask by `rate`; valid only because accepted values are `0/1`.
  - Multiple regmaps over a paged MDIO transport increase risk of stale `smdio_badr` assumptions if low-level access patterns change.
- Study notes:
  - This file shows how far the shared GSWIP abstraction can stretch: same DSA core behavior, but totally different transport and optional PCS block.
  - The SGMII PCS path is the most ABI-sensitive logic here.
