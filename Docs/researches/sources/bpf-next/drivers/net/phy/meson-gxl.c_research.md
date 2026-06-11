# Research: sources/bpf-next/drivers/net/phy/meson-gxl.c

Source group: `group-002696-f9adeaa05059`
Grouped report: `Docs/researches/groups/group-002696-f9adeaa05059_research.md`

## `sources/bpf-next/drivers/net/phy/meson-gxl.c`
- Purpose: PHY driver for Amlogic Meson internal PHYs. One path handles Meson GXL with custom banked test-register access; another reuses SMSC PHY support for Meson G12A.
- Important symbols/config:
  - Banked register interface: `meson_gxl_open_banks()`, `meson_gxl_close_banks()`, `meson_gxl_read_reg()`, `meson_gxl_write_reg()` using `TSTCNTL/TSTREAD1/TSTWRITE`.
  - Init tuning: `meson_gxl_config_init()` programs fractional PLL registers in the BIST bank.
  - ANEG workaround: `meson_gxl_read_status()` validates completed autonegotiation by checking WOL-bank bit `LPI_STATUS_RSV12`, `MII_LPA`, and `MII_EXPANSION`; if the result looks corrupted it restarts autonegotiation.
  - Driver table: one entry for `0x01814400` (GXL internal PHY), one for `0x01803301` (G12A internal PHY using `smsc_phy_*`/`lan87xx_read_status`).
- Dependencies: Linux PHY core, SMSC PHY helpers (`smsc_phy_*`, `lan87xx_read_status`), `FIELD_PREP`, MII register definitions.
- Integration role: board/internal-PHY support for Amlogic SoCs, blending custom low-level register access with generic or SMSC behavior.
- Risks/study notes:
  - Bank access relies on open/read-or-write/close sequencing for every operation; failures mid-sequence still call close, which is good, but every access is expensive.
  - The autoneg retry heuristic is based on a “magic bit” comment and may be fragile across silicon revisions.
  - G12A support is effectively an adapter entry into the SMSC driver model rather than a standalone implementation.
