# Research: sources/bpf-next/drivers/net/ethernet/intel/igc/igc_phy.c

Source group: `group-002517-784e8a5412df`
Grouped report: `Docs/researches/groups/group-002517-784e8a5412df_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igc/igc_phy.c`

- Purpose: PHY-side control helpers for reset, ID/link detection, copper autonegotiation, MDIC/XMDIO register access, and GPY-specific register plumbing.
- Important symbols:
  - Reset/power/link primitives: `igc_check_reset_block`, `igc_phy_hw_reset`, `igc_phy_has_link`, `igc_power_up_phy_copper`, `igc_power_down_phy_copper`.
  - Bring-up path: `igc_setup_copper_link` -> `igc_copper_link_autoneg` -> `igc_phy_setup_autoneg` -> `igc_wait_autoneg`.
  - Register accessors:
    - Clause 22 style via `igc_read_phy_reg_mdic` / `igc_write_phy_reg_mdic`.
    - XMDIO/MMD via `__igc_access_xmdio_reg`, `igc_read_xmdio_reg`, `igc_write_xmdio_reg`.
    - GPY wrapper API via `igc_read_phy_reg_gpy` / `igc_write_phy_reg_gpy`, which dispatches between MDIC and XMDIO based on encoded offset bits.
  - Info helpers: `igc_get_phy_id`, `igc_read_phy_fw_version`, `igc_check_downshift`.
- Dependencies:
  - `igc_phy.h` and transitively `igc_mac.h`.
  - PHY access is mediated through `hw->phy.ops.*` callbacks for semaphore acquisition and register I/O.
  - Uses standard MII register/constants plus driver-specific GPY/MMD encodings and MAC-side registers like `IGC_MDIC`, `IGC_CTRL`, `IGC_I225_PHPM`.
- Integration role:
  - `igc_main.c` uses these helpers during reset/open/close/watchdog/link maintenance.
  - This file provides the concrete PHY operations that higher-level MAC/driver code depends on for autoneg, link validation, and firmware/version reads.
- Risks:
  - Many flows are polling-based with micro/millisecond delays; failures here directly lengthen open/reset paths.
  - `igc_phy_hw_reset` explicitly suppresses `IGC_ERR_BLK_PHY_RESET` by converting it to success, which is intentional but easy to misread.
  - Autoneg advertisement logic rewrites multiple registers and mixes speed/duplex bits with flow-control advertisement; incorrect masks would change link partner negotiation behavior.
  - GPY access relies on encoded `offset` format (`FIELD_GET(GPY_MMD_MASK, offset)`); callers must provide the expected composite register IDs.
- Study notes:
  - The key architectural pattern is “generic higher-level flow, hardware-specific low-level ops”: this file mostly sequences `phy->ops` rather than owning the bus transport itself.
  - For link bring-up research, the most relevant functions are `igc_setup_copper_link`, `igc_phy_setup_autoneg`, and `igc_phy_has_link`.
