# Research: sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-debugfs.c

Source group: `group-002388-0b655c36c64b`
Grouped report: `Docs/researches/groups/group-002388-0b655c36c64b_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-debugfs.c`
- Purpose: debugfs interface for ad hoc register inspection and modification of XGMAC, XPCS/MDIO, XP property, and I2C blocks.
- Important symbols/config:
  - Shared parsers: `xgbe_common_read`, `xgbe_common_write`.
  - Per-block file ops for register address/value pairs: `xgmac_*`, `xpcs_*`, `xprop_*`, `xi2c_*`.
  - Lifecycle: `xgbe_debugfs_init`, `xgbe_debugfs_exit`, `xgbe_debugfs_rename`.
- Dependencies:
  - Linux debugfs, simple file helpers, `kasprintf`, `kstrtouint`.
  - Hardware access macros from `xgbe-common.h`: `XGMAC_IOREAD/WRITE`, `XMDIO_READ/WRITE`, `XP_IOREAD/WRITE`, `XI2C_IOREAD/WRITE`.
  - `pdata` debugfs scratch fields like `debugfs_xgmac_reg`, `debugfs_xpcs_mmd`, `debugfs_xprop_reg`.
- Integration role:
  - Gives developers a live escape hatch for register-level debugging without recompiling the driver.
  - Conditionally exposes XP/I2C and AN workaround knobs based on mapped resources and `vdata` flags.
- Risks:
  - Raw write access is powerful and unsafe; incorrect values can desynchronize or hang hardware.
  - No range validation on user-selected register offsets/MMDs beyond integer parsing.
  - Read/write helpers require single-shot access (`*ppos == 0`) and fixed small input buffers.
- Study notes:
  - XPCS accesses here go through MDIO callback path, not direct MMIO windowing, which makes it useful for validating that higher-level MDIO plumbing works.
  - Debugfs directory name tracks netdev rename via `xgbe_debugfs_rename`.
