# Research: sources/bpf-next/drivers/media/dvb-frontends/drxd_hard.c

Source group: `group-002114-af91b18f7b27`
Grouped report: `Docs/researches/groups/group-002114-af91b18f7b27_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/drxd_hard.c`
Purpose: main DRXD demodulator implementation. It performs low-level I2C register access, firmware download, hardware initialization, DVB frontend integration, tune/start/stop control, AGC handling, clock correction, and optional diversity setup.

Important symbols/configuration:
- Firmware filenames: `DRX_FW_FILENAME_A2`, `DRX_FW_FILENAME_B1`
- I2C protocol flags: `DRX_I2C_RMW`, `DRX_I2C_BROADCAST`, `DRX_I2C_CLEARCRC`, `DRX_I2C_SINGLE_MASTER`
- Driver state enums:
  - `CSCDState` for clock-deviation scan lifecycle
  - `CDrxdState` for uninitialized/stopped/started
  - `AGC_CTRL_MODE`
  - `OperationMode` including diversity front/end
- `struct drxd_state` is the central object:
  - embeds `dvb_frontend`, cached frontend properties, I2C/device/config handles
  - stores chip capabilities (`type_A`, `PGA`, `diversity`)
  - stores live AGC/noise/clock settings
  - stores pointers to selected init/reset tables and firmware image
- Core low-level helpers:
  - `Read16/Read32/Write16/Write32`, `WriteBlock`, `WriteTable`
  - `DownloadMicrocode()` parses block-oriented firmware format and writes with `DRX_I2C_CLEARCRC`
- Bring-up/control flow:
  - `CDRXD()` seeds software defaults from config and hardcoded policy
  - `SetDeviceTypeId()` probes silicon type and selects table sets/firmware filename
  - `DRXD_init()` performs reset, HI/CC setup, firmware download, subsystem init, AGC restore, version write, and leaves the chip stopped
  - `DRX_Start()` programs channel parameters, FE IF increment, SC parameters, starts lock tracking, output controller, and optional diversity mode
  - `DRX_Stop()` halts OC and subsystem processors
- DVB integration:
  - `drxd_attach()`, `drxd_init()`, `drxd_set_frontend()`, `drxd_read_status()`, `drxd_read_signal_strength()`, and other `dvb_frontend_ops`

Dependencies:
- Linux firmware loader, I2C API, mutexes, delays, DVB frontend core
- Register/bitfield namespaces and table arrays from `drxd_firm.h`/`drxd_map_firm.h`
- Board-level `drxd_config`, especially `osc_deviation`, `clock`, `IF`, gate control, and demod I2C address

Integration role:
- This is the executable glue between the DVB frontend API and the DRXD register/firmware world.
- Uses config and live tuner callbacks to coordinate tuner programming, demod bring-up, clock correction, and MPEG TS output enablement.
- Handles A2/B1 divergence mostly by selecting tables and using `type_A`/`B_*` register paths.

Risks:
- Error handling is inconsistent: many helper writes ignore intermediate failures or combine statuses with `|=`.
- `HI_CfgCommand()` ignores return values from several `Write16()` calls before the final command.
- `DRX_Start()` currently forces all autodetect flags with `#if 1`, effectively overriding frontend-requested transmission/guard/constellation/hierarchy/rate specificity.
- Several routines assume exact register semantics and magic values; e.g. `StopOC()` sets `ocModeLop |= 0x2` with only a comment.
- Lock/readiness polling uses busy retry loops with minimal diagnostics.
- `drxd_sleep()` only disables MPEG output; it does not fully power down or stop processors.
- `Read16()` returns register value on success and `-1` on failure, so callers using the return value as status must be careful.
- Firmware lifetime: `load_firmware()` duplicates firmware into `state->microcode`, but `drxd_release()` frees only `state`, not the duplicated buffer in visible code.

Study notes:
- `WriteTable()` interprets the static table format from `drxd_firm.c`: 32-bit address, 16-bit word count, payload words, sentinel end.
- `CorrectSysClockDeviation()` is called once MPEG lock is seen; it derives system clock from IF increment and bandwidth, then updates external clock correction via callback.
- `ConfigureMPEGOutput()` behaves differently for diversity-front mode versus default/non-diversity output.
- `drxd_attach()` performs only minimal reachability/init for gate control; full hardware initialization is deferred to `.init`.
