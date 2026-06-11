## `sources/bpf-next/drivers/media/dvb-frontends/drxd.h`
Purpose: public configuration/attach header for the Micronas DRXD DVB-T demodulator driver. It exposes the board-specific configuration contract used by the implementation in `drxd_hard.c`.

Important symbols/configuration:
- `struct drxd_config` carries bus/topology and clocking details:
  - `pll_address`, `pll_type` with supported constants `DRXD_PLL_NONE`, `DRXD_PLL_DTT7520X`, `DRXD_PLL_MT3X0823`
  - `clock`, `IF`, `insert_rs_byte`
  - `demod_address`, `demoda_address`, `demod_revision`
  - `disable_i2c_gate_ctrl` to avoid wedging the bus when tuner is not behind the demod’s I2C gate
  - `osc_deviation` callback for reading/updating oscillator deviation in ppm-like units
- `drxd_attach(...)` is the single exported constructor. The `#if IS_REACHABLE(CONFIG_DVB_DRXD)` stub logs and returns `NULL` when disabled in Kconfig.

Dependencies:
- Linux types/I2C headers
- `struct dvb_frontend`/`struct device` are referenced through the attach prototype, so callers integrate it into the DVB frontend stack.

Integration role:
- This is the ABI surface for board drivers instantiating the demod.
- The callback and gate-control fields directly influence runtime calibration and tuner access paths in `drxd_hard.c`.

Risks:
- Misstating `disable_i2c_gate_ctrl` can wedge the shared I2C bus.
- Wrong `clock`/`IF`/address values would misconfigure low-level register programming and firmware startup.
- The `osc_deviation` callback contract is implicit; no units or error semantics are documented here.

Study notes:
- `demoda_address` and `demod_revision` are present in config but not visible in this subset’s implementation path.
- The header is intentionally thin; most behavior is encoded in firmware tables and register programming elsewhere.

## `sources/bpf-next/drivers/media/dvb-frontends/drxd_firm.c`
Purpose: static firmware/register-programming tables for DRXD A2/B1 variants. This file is data-heavy and supplies the byte streams consumed by `WriteTable()` in `drxd_hard.c`.

Important symbols/configuration:
- Encoding macros:
  - `ADDRESS`, `LENGTH`, `DATA16`
  - `WRBLOCK(a,l)` for block writes, `WR16(a,d)` for single 16-bit register writes
  - `END_OF_TABLE` sentinel `0xFFFFFFFF`
- HI patch tables:
  - `DRXD_InitAtomicRead` installs a tiny helper routine in HI RAM.
  - `DRXD_HiI2cPatch_1` and `_3` patch B1 I2C-address selection behavior using MPEG output pins.
- Initialization/reset tables grouped by subsystem and chip revision:
  - FE: `DRXD_InitFEA2_1/_2`, `DRXD_InitFEB1_1/_2`
  - CP/CE/EQ/EC: `DRXD_InitCPA2`, `DRXD_InitCEA2`, `DRXD_InitEQA2`, `DRXD_InitECA2`, and B1 equivalents
  - reset helpers: `DRXD_ResetCEFR`, `DRXD_ResetECRAM`, `DRXD_ResetECA2`
  - SC: `DRXD_InitSC`
  - diversity: `DRXD_InitDiversityFront`, `DRXD_InitDiversityEnd`, `DRXD_DisableDiversity`, `DRXD_StartDiversityFront`, `DRXD_StartDiversityEnd`, `DRXD_DiversityDelay8MHZ`, `DRXD_DiversityDelay6MHZ`

Dependencies:
- `drxd_firm.h` and thus the register/bitfield namespace from `drxd_map_firm.h`
- Consumed exclusively through `WriteTable()` and table-pointer selection in `drxd_hard.c`

Integration role:
- Encodes most hardware bring-up policy: FE/CP/CE/EQ/EC defaults, shadow-register corrections, reset sequences, and diversity mode presets.
- Separates A2 and B1 silicon paths without branching in the table application code.

Risks:
- Tables are opaque bytecode-like data; accidental edits are hard to review.
- Comments note the file should be generated from settings, but it is hand-maintained here.
- Some reset logic is duplicated inline instead of reusing `DRXD_ResetECRAM`, increasing drift risk.
- Register sequences are order-sensitive; incorrect length/address pairs would silently corrupt hardware state.

Study notes:
- `WRBLOCK` lengths are in 16-bit words, while `WriteTable()` multiplies by 2 before writing bytes.
- B1 diversity and I2C patching rely on many `B_*` register definitions from the map header.
- The file contains no executable control flow beyond static array layout; interpretation happens in `drxd_hard.c`.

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

## `sources/bpf-next/drivers/media/dvb-frontends/drxd_map_firm.h`
Purpose: reduced register map and bitfield header for the DRX3973D/related DRXD firmware interface. It defines the numeric addresses and masks used by both the firmware tables and the runtime driver.

Important symbols/configuration:
- Covers major blocks for both A and B silicon namespaces:
  - `HI_*`, `SC_*`, `FE_*`, `FT_*`, `CP_*`, `CE_*`, `EQ_*`, `EC_*`, `CC_*`, `LC_*`
  - mirrored `B_*` variants for B1 devices
- Defines command values and masks, e.g.:
  - `HI_RA_RAM_SRV_CMD_*`
  - `SC_RA_RAM_OP_PARAM_*`, `SC_RA_RAM_OP_AUTO_*`
  - lock bits `SC_RA_RAM_LOCK_*`
  - many FE AGC bitfields and OC output-control masks
- Includes reset/default `__PRE` values used to restore diversity-related registers.

Dependencies:
- Included by `drxd_firm.h`, then used transitively by both `drxd_firm.c` and `drxd_hard.c`.

Integration role:
- This file is effectively the hardware ABI for the driver subset.
- Runtime code reads/writes these numeric addresses directly; firmware tables encode them into byte streams.

Risks:
- The header intentionally omits most original definitions; if new runtime code needs missing registers, it must restore them carefully.
- A/B namespaces are easy to mix up because many symbols differ only by `B_` prefix.
- Some values are critical defaults (`__PRE`) and some are control masks; misuse would be hard to detect at compile time.

Study notes:
- The comment explains this was shrunk from a much larger generated/register-assembler dump.
- Good entry points for understanding runtime behavior are the `SC_*`, `FE_AG_*`, and `EC_OC_*` groups, since most control flow touches them.

## `sources/bpf-next/drivers/media/dvb-frontends/drxk.h`
Purpose: separate public configuration/attach header for the DRX-K demodulator family. It is adjacent to DRXD but not used by the DRXD implementation shown here.

Important symbols/configuration:
- `struct drxk_config` exposes board integration knobs:
  - transport mode: `parallel_ts`, `dynamic_clk`
  - bus topology: `single_master`, `no_i2c_bridge`
  - error-pin config: `enable_merr_cfg`
  - antenna GPIO routing: `antenna_gpio`, `antenna_dvbt`
  - electrical/I2C limits: `mpeg_out_clk_strength`, `chunk_size`
  - firmware selection: `microcode_name`
  - compatibility knob: `qam_demod_parameter_count`, with auto-detect when `<= 0`
- `drxk_attach()` is the exported constructor, guarded by `CONFIG_DVB_DRXK`.

Dependencies:
- Linux types/I2C headers
- DVB frontend type via the attach prototype

Integration role:
- Board drivers use this as the attach-time ABI for DRX-K hardware, analogous to `drxd.h` for DRXD.
- The extensive field comments document board-level behavior more clearly than the DRXD header.

Risks:
- The meaning of antenna GPIO polarity is subtle and easy to misconfigure.
- `qam_demod_parameter_count` encodes firmware-version-specific protocol behavior; wrong values would likely break tuning commands.
- `chunk_size` directly affects I2C transaction sizing and must match adapter/hardware limits.

Study notes:
- This file is purely interface/documentation; no implementation is visible in the provided subset.
- Compared with `drxd.h`, it has stronger inline documentation and a richer firmware/protocol compatibility surface.
