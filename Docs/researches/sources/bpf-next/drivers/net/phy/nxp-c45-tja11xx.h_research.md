# Research: sources/bpf-next/drivers/net/phy/nxp-c45-tja11xx.h

Source group: `group-002699-66196256ba9e`
Grouped report: `Docs/researches/groups/group-002699-66196256ba9e_research.md`

## `sources/bpf-next/drivers/net/phy/nxp-c45-tja11xx.h`
- Purpose: Shared private definitions for the NXP C45 driver and optional MACsec implementation.
- Important symbols/config:
  - `struct nxp_c45_phy` is the cross-file private state carrier for PHY, PTP, SKB queues, GPIO/PTP config, MACsec pointer, and mode flags.
  - `VEND1_PORT_FUNC_ENABLES` is shared with both the main and MACsec files.
- Dependencies:
  - Includes `<linux/ptp_clock_kernel.h>` and relies on `struct nxp_c45_phy_data` being visible to users of the header.
  - Uses `IS_ENABLED(CONFIG_MACSEC)` to provide real prototypes or inline no-op stubs.
- Integration role:
  - This header is the boundary between the base PHY driver and the MACsec extension file.
- Risks:
  - `struct nxp_c45_phy` references `const struct nxp_c45_phy_data *phy_data`, but the main C file mostly fetches driver data directly instead of populating that field; it appears unused in the visible code.
- Study notes:
  - The conditional stub pattern keeps the base driver buildable without `CONFIG_MACSEC`.
