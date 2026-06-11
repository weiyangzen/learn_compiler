# Research: sources/bpf-next/drivers/media/dvb-frontends/drxd_firm.h

Source group: `group-002114-af91b18f7b27`
Grouped report: `Docs/researches/groups/group-002114-af91b18f7b27_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/drxd_firm.h`
Purpose: shared firmware/constants header bridging the table data and the runtime driver.

Important symbols/configuration:
- Driver version constants: `VERSION_MAJOR 1`, `VERSION_MINOR 4`, `VERSION_PATCH 23`; packed into a register later by `drxd_hard.c`.
- Timing/retry constants:
  - `DRXD_MAX_RETRIES`
  - `HI_I2C_DELAY`, `HI_I2C_BRIDGE_DELAY`
  - scan/calibration constants such as `DRXD_OSCDEV_DO_SCAN`, `DRXD_OSCDEV_STEP`, `DRXD_SCAN_TIMEOUT`
- Bandwidth constants in Hz-ish fixed-point register units:
  - `DRXD_BANDWIDTH_8MHZ_IN_HZ`, `...7MHZ...`, `...6MHZ...`
- Equalizer/TPS power offsets and AGC defaults:
  - `EQ_TD_TPS_PWR_*`
  - `DRXD_DEF_AG_PWD_CONSUMER`, `DRXD_DEF_AG_PWD_PRO`, `DRXD_DEF_AG_AGC_SIO`
- Diversity IR lengths: `IRLEN_COARSE_*`, `IRLEN_FINE_*`

Dependencies:
- Includes `drxd_map_firm.h` for register definitions.
- Declares all exported table arrays and external microcode blobs/lengths.

Integration role:
- Central constant namespace used by both table construction and runtime logic.
- The external declarations define the linkage contract between `drxd_firm.c`, firmware blob objects, and `drxd_hard.c`.

Risks:
- This mixes semantic constants, firmware declarations, and hardware timing values in one place; changes can affect both compile-time tables and runtime calculations.
- Microcode arrays `DRXD_A2_microcode`/`DRXD_B1_microcode` are declared but not shown in this subset; runtime may instead load external firmware files.

Study notes:
- `HI_TR_FUNC_ADDR` is duplicated from the map namespace as a convenience alias.
- `DRXD_FE_CTRL_MAX` is the common AGC bound checked throughout `drxd_hard.c`.
