# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/falcon_boards.c

Source group: `group-002639-76dcc9f60743`
Grouped report: `Docs/researches/groups/group-002639-76dcc9f60743_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/falcon_boards.c`
- Purpose: board-level support layer for specific Falcon boards. It decodes board revision/type, initializes per-board sensors and power control, exposes board LED behavior, and implements hardware monitoring callbacks used by the main Falcon driver.
- Important symbols/config:
  - Revision decode macros: `FALCON_BOARD_TYPE/MAJOR/MINOR`.
  - Board IDs: `FALCON_BOARD_SFE4001`, `SFE4002`, `SFE4003`, `SFN4112F`.
  - LM87 support gated by `CONFIG_SENSORS_LM87`: `ef4_init_lm87()`, `ef4_fini_lm87()`, `ef4_check_lm87()`, plus limit tables like `sfe4002_lm87_regs[]`.
  - SFE4001-specific power sequencing via PCA9539 I/O expander and MAX6647 sensor: `sfe4001_poweron()`, `sfe4001_poweroff()`, `phy_flash_cfg` sysfs attribute.
  - Board ops registry: `board_types[]` and `falcon_probe_board()`.
- Dependencies/integration:
  - Uses the bit-banged I2C adapter initialized in `falcon.c` and stores clients in `struct falcon_board`.
  - Supplies per-board callbacks (`init`, `init_phy`, `fini`, `set_id_led`, `monitor`) consumed through `falcon_board(efx)->type`.
  - Calls PHY-specific helpers such as `falcon_qt202x_set_led()`, `falcon_txc_set_gpio_*()`, and `tenxpress_set_id_led()`.
- Risks/fragile areas:
  - SFE4001 power control is stateful and timing-sensitive; it mixes GPIO expander writes, long sleeps, and PHY special/reflash mode handling.
  - `phy_flash_cfg_store()` changes PHY mode under RTNL and assumes device is not running; misuse returns `-EBUSY` but sequencing errors could still disrupt MAC stats/power state.
  - Sensor alarm logic is board-revision-sensitive, with some faults intentionally masked for bad early hardware revisions.
  - LM87 fallback stubs under disabled config silently no-op, so thermal protection depends on kernel config.
- Study notes:
  - `board_types[]` is the main dispatch table; each supported board maps to distinct init/monitor/LED behavior.
  - SFE4001 is the most complex board path because it controls PHY power externally and exposes a sysfs knob for flash-config mode.
  - Thermal policy is explicit in this file: board ambient vs controller junction limits are encoded as register programming tables, not dynamic policy.
