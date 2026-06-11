## `sources/bpf-next/drivers/iio/imu/bmi323/bmi323_core.c`
- Purpose: main IIO core for Bosch BMI323 IMU, covering accel/gyro/temp/step channels, gesture and motion events, triggered buffering, FIFO mode, interrupt handling, probe/init, and runtime PM.
- Important symbols: `struct bmi323_data` is the central state; `bmi323_hw[]` binds per-sensor data/config registers and scale tables; `bmi323_channels[]`, `bmi323_info`, `bmi323_buffer_ops`, and `bmi323_trigger_ops` define the IIO ABI. Extended-register access is serialized through `bmi323_{read,write,update}_ext_reg()` because the datasheet forbids other bus traffic mid-transaction.
- Dependencies/integration: relies heavily on `regmap`, IIO core/buffer/event/trigger APIs, regulators, fwnode IRQ lookup, and register/bitfield definitions from `bmi323.h`. Bus drivers only provide regmap and call `bmi323_core_probe()`, while PM users consume exported `bmi323_core_pm_ops`.
- Risks/study notes: there are many mode interactions to reason about: FIFO requires equal accel/gyro ODRs, tap/step features require accel ODR >= 200 Hz, and runtime PM saves/restores both normal and extended registers. Timestamping is approximate in FIFO mode (`old_fifo_tstamp` to `fifo_tstamp` interpolation), and several paths convert hardware units manually, so unit/range validation is a likely review focus.

## `sources/bpf-next/drivers/iio/imu/bmi323/bmi323_i2c.c`
- Purpose: I2C transport glue for BMI323, building a custom regmap bus around the chip’s “two dummy bytes on read” protocol quirk.
- Important symbols: `struct bmi323_i2c_priv` owns the client and temporary RX buffer sized for worst-case FIFO reads; `bmi323_regmap_i2c_read()` strips dummy bytes; `bmi323_i2c_regmap_config` sets 8-bit registers and 16-bit little-endian values.
- Dependencies/integration: depends on `bmi323.h` constants and the exported `bmi323_core_probe()`/`bmi323_core_pm_ops`. ACPI, OF, and legacy I2C IDs all map to the same core driver.
- Risks/study notes: the read path treats any `i2c_transfer()` result `< 0` as failure but does not verify “exactly 2 messages transferred”, which is worth noticing. The ACPI comment documents an intentional shared HID conflict mitigation via chip-ID validation in core probe.

## `sources/bpf-next/drivers/iio/imu/bmi323/bmi323_spi.c`
- Purpose: SPI transport glue for BMI323, wrapping the device-specific read/write framing in a regmap bus.
- Important symbols: `bmi323_regmap_spi_read()` uses `spi_write_then_read()`, while `bmi323_regmap_spi_write()` rewrites the outgoing buffer so the first byte becomes a dummy/pad byte and the register address is shifted into the transmitted stream. `bmi323_spi_regmap_config` declares `pad_bits = 8` and `read_flag_mask = BIT(7)`.
- Dependencies/integration: exports only the bus-specific `probe`; all functional behavior stays in `bmi323_core_probe()` and shared PM ops.
- Risks/study notes: `bmi323_regmap_spi_write()` mutates the provided data buffer in place, which is intentional for this regmap callback style but is the transport-specific subtlety to remember when auditing.

## `sources/bpf-next/drivers/iio/imu/bno055/Kconfig`
- Purpose: Kconfig entrypoints for the Bosch BNO055 family.
- Important symbols/config: `BOSCH_BNO055` is the common tristate selecting `IIO_BUFFER` and `IIO_TRIGGERED_BUFFER`; bus frontends are `BOSCH_BNO055_SERIAL` and `BOSCH_BNO055_I2C`, with `REGMAP` or `REGMAP_I2C` selected as needed.
- Dependencies/integration: serial support depends on `SERIAL_DEV_BUS`; I2C support depends on `I2C`. Common functionality is split so transports pull in the shared core.
- Risks/study notes: there is no SPI frontend here; only UART and I2C are selectable in this subset.

## `sources/bpf-next/drivers/iio/imu/bno055/Makefile`
- Purpose: build wiring for BNO055 objects.
- Important symbols/config: `bno055.o` is the shared core object under `CONFIG_BOSCH_BNO055`; `bno055_ser.o` aggregates `bno055_ser_core.o` plus optional `bno055_ser_trace.o`; `CFLAGS_bno055_ser_trace.o := -I$(src)` exists so `define_trace.h` finds the local header.
- Dependencies/integration: separate module outputs are `bno055_ser` and `bno055_i2c`, both depending on the common symbol namespace `IIO_BNO055`.
- Risks/study notes: trace support is conditional on `CONFIG_TRACING`; that matters because the serial backend emits tracepoints for fragile protocol debugging.

## `sources/bpf-next/drivers/iio/imu/bno055/bno055.c`
- Purpose: shared BNO055 IIO driver implementing register layout, regmap policy, mode management, calibration loading, sysfs/debugfs ABI, direct reads, and triggered-buffer reads.
- Important symbols: `struct bno055_priv` holds regmap, mode state, UID, reset resources, scan buffer, and debugfs handle; `bno055_regmap_config` uses a page-windowed regmap with custom readable/writeable/volatile filters; `bno055_operation_mode_set()` is the key state transition helper, including reset-and-reinit when entering fusion modes.
- Dependencies/integration: uses firmware blobs for calibration (`bno055-caldata-<uid>.dat` fallback to generic), optional reset GPIO/clock, IIO sysfs/debugfs/triggered-buffer APIs, and is called by bus frontends via `bno055_probe()`. Fusion-vs-AMG mode changes gate which channels/configs are available and how `read_avail` behaves.
- Risks/study notes: many ABI values are mode-dependent rather than static; writes in fusion mode often become “virtual success” because hardware autoselects a fixed config. The buffer path has nontrivial quaternion handling and burst-gap coalescing via `xfer_burst_break_thr`, so scan-mask-dependent correctness is a key study area.

## `sources/bpf-next/drivers/iio/imu/bno055/bno055.h`
- Purpose: small shared header for BNO055 frontends.
- Important symbols: `bno055_probe()` is the common entrypoint; `bno055_regmap_config` is exported for transport-specific regmap setup.
- Dependencies/integration: intentionally minimal, hiding almost all implementation details in `bno055.c`.
- Risks/study notes: the `sw_reset` boolean passed to `bno055_probe()` is transport-sensitive; serial disables software reset in this subset.

## `sources/bpf-next/drivers/iio/imu/bno055/bno055_i2c.c`
- Purpose: simple I2C frontend for BNO055.
- Important symbols: hard-coded `BNO055_I2C_XFER_BURST_BREAK_THRESHOLD 3` tunes common-core burst grouping for the I2C transport; probe builds a standard I2C regmap from `bno055_regmap_config` and calls `bno055_probe(..., true)` to allow SW reset.
- Dependencies/integration: OF compatible is `bosch,bno055`; no PM hooks are defined here, so common code handles runtime behavior internally rather than via explicit `dev_pm_ops`.
- Risks/study notes: the transport is intentionally thin; almost all behavior differences versus serial come from the threshold constant and the `sw_reset` capability flag.

## `sources/bpf-next/drivers/iio/imu/bno055/bno055_ser_core.c`
- Purpose: UART/serdev transport layer for BNO055, implementing the chip’s packetized register protocol and a retrying RX/TX state machine.
- Important symbols: `struct bno055_ser_priv` tracks expected response type, response buffer, RX FSM state, stale-command handling, and command completion. `bno055_ser_send_cmd()` wraps retries/timeouts; `bno055_ser_receive_buf()` parses `0xEE` error/status and `0xBB` read-response packets and feeds `bno055_ser_handle_rx()`.
- Dependencies/integration: uses `serdev`, `completion`, `mutex`, local tracepoints from `bno055_ser_trace.h`, and hands a custom regmap bus into `bno055_probe(..., false)`. The comments document why serial transport forces `sw_reset = false`.
- Risks/study notes: the implementation is dominated by hardware workarounds: 2-byte chunked TX with 2–3 ms gaps, retries on `STATUS_FAIL`, and stale command recovery after interrupted waits. This is the main file to read for protocol robustness and race handling.

## `sources/bpf-next/drivers/iio/imu/bno055/bno055_ser_trace.c`
- Purpose: tracepoint instantiation unit for the serial backend.
- Important symbols: only `#define CREATE_TRACE_POINTS` and inclusion of `bno055_ser_trace.h`.
- Dependencies/integration: required so the `TRACE_EVENT` definitions in the header produce actual tracepoints when tracing is enabled.
- Risks/study notes: no logic here; build wiring from the Makefile is what makes these tracepoints exist.

## `sources/bpf-next/drivers/iio/imu/bno055/bno055_ser_trace.h`
- Purpose: tracepoint definitions for serial transport observability.
- Important symbols: `send_chunk`, `cmd_retry`, `write_reg`, `read_reg`, and `recv` events capture raw byte streams and retry behavior. `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE bno055_ser_trace` are set for local header generation.
- Dependencies/integration: used only by `bno055_ser_core.c` and built conditionally under `CONFIG_TRACING`.
- Risks/study notes: tracepoints include raw register/data bytes, which is useful for protocol debugging but can be verbose; no filtering logic is present here.

## `sources/bpf-next/drivers/iio/imu/fxos8700.h`
- Purpose: shared declaration header for FXOS8700 bus frontends.
- Important symbols: exported `fxos8700_regmap_config` and `fxos8700_core_probe()`.
- Dependencies/integration: lets I2C/SPI frontends stay minimal and share the same core.
- Risks/study notes: header exposes a `use_spi` argument, but the visible core does not materially branch on it.

## `sources/bpf-next/drivers/iio/imu/fxos8700_core.c`
- Purpose: core IIO driver for the NXP FXOS8700 accel+mag combo, supporting direct reads plus scale/ODR configuration.
- Important symbols: `fxos8700_regmap_config` constrains readable/writeable ranges; `struct fxos8700_data` holds regmap, trigger placeholder, and a 3-sample DMA-aligned buffer; `fxos8700_channels[]` exposes accel and magnetometer axes with shared scale and sample-frequency controls.
- Dependencies/integration: relies on `regmap`, `IIO`, and bus frontends to provide transport. Probe performs chip-ID validation, sensor init, then registers a single IIO device named by bus ID or default `"fxos8700"`.
- Risks/study notes: the file explicitly says buffer/trigger/IRQ support is TODO. There are chip-behavior workarounds: accel range and ODR changes require standby mode even when the datasheet suggests otherwise, and accel data are 14-bit left-justified while magnetometer data are full 16-bit.

## `sources/bpf-next/drivers/iio/imu/fxos8700_i2c.c`
- Purpose: I2C frontend for FXOS8700.
- Important symbols: probe creates an I2C regmap from `fxos8700_regmap_config`, optionally uses the I2C device ID string as the device name, and calls `fxos8700_core_probe(..., false)`.
- Dependencies/integration: matches via I2C ID, ACPI `"FXOS8700"`, and OF compatible `"nxp,fxos8700"`.
- Risks/study notes: error handling is older-style than some other files here, using `dev_err` instead of `dev_err_probe`; functionally it is otherwise thin glue.

## `sources/bpf-next/drivers/iio/imu/fxos8700_spi.c`
- Purpose: SPI frontend for FXOS8700.
- Important symbols: probe uses `devm_regmap_init_spi()` and passes the SPI device ID name plus `use_spi = true` into `fxos8700_core_probe()`.
- Dependencies/integration: matches via SPI ID, ACPI, and OF similarly to the I2C frontend.
- Risks/study notes: no SPI-specific behavior is visible in the core subset, so `use_spi` currently looks more like future-proofing than an active branch point.

## `sources/bpf-next/drivers/iio/imu/inv_icm42600/Kconfig`
- Purpose: Kconfig for InvenSense ICM-426xx common core plus I2C/SPI transports.
- Important symbols/config: `INV_ICM42600` selects `IIO_BUFFER` and `IIO_INV_SENSORS_TIMESTAMP`; bus options `INV_ICM42600_I2C` and `INV_ICM42600_SPI` select common core plus transport-specific regmap backends.
- Dependencies/integration: I2C depends on `I2C`, SPI on `SPI_MASTER`. The module names are explicitly documented as `inv-icm42600-i2c` and `inv-icm42600-spi`.
- Risks/study notes: the timestamp helper dependency is important because buffer timing logic in visible source depends on it heavily.

## `sources/bpf-next/drivers/iio/imu/inv_icm42600/Makefile`
- Purpose: object composition for the ICM-426xx driver family.
- Important symbols/config: common module `inv-icm42600.o` aggregates `core`, `gyro`, `accel`, `temp`, and `buffer`; separate transport modules are `inv-icm42600-i2c.o` and `inv-icm42600-spi.o`.
- Dependencies/integration: this subset omits visible `gyro`, `temp`, and transport source files, so the Makefile is the main evidence that the driver is split into per-sensor and per-bus units.
- Risks/study notes: any analysis of full behavior must account for those missing compilation units; only accel/buffer/core are visible here.

## `sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600.h`
- Purpose: central shared header for register definitions, enums, state structs, FIFO API, and cross-file declarations.
- Important symbols: `struct inv_icm42600_state` is the driver-wide object shared by gyro and accel IIO devices; enums define chip variants, modes, full-scale values, ODRs, and filters; register macros encode banked “virtual” addresses and bitfields for config, FIFO, interrupts, WoM/APEX, and offsets.
- Dependencies/integration: pulls in IIO, runtime PM, regulators, mount-matrix support, and `inv_sensors_timestamp`; function prototypes show the division of labor among core, accel, gyro, temp, and buffer units.
- Risks/study notes: this header is dense and is the best map of hardware/ABI surface. The banked register scheme and mixed endian rules are central to understanding why core regmap config and FIFO parsing look the way they do.

## `sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_accel.c`
- Purpose: accelerometer-side IIO device for ICM-426xx, including direct reads, scale/ODR/calibration bias controls, scan-mode setup, FIFO parsing, and wake-on-motion event support.
- Important symbols: `struct inv_icm42600_sensor_state` in private data stores accel scale table, requested power mode, filter, and timestamp helper; `inv_icm42600_accel_channels[]` exposes XYZ, temp, timestamp, and a ROC event channel; `inv_icm42600_accel_update_scan_mode()` and `inv_icm42600_accel_parse_fifo()` integrate accel into the shared FIFO engine.
- Dependencies/integration: depends on shared state/config helpers from `core`, FIFO helpers from `buffer`, temp helpers from `inv_icm42600_temp.h`, and `inv_sensors_timestamp`. Probe is indirect: `inv_icm42600_core_probe()` creates shared state, then calls `inv_icm42600_accel_init()`.
- Risks/study notes: power mode and ODR are tightly coupled; unsupported mode/ODR pairs are rejected or coerced. WoM threshold handling converts between ROC units and an 8-bit threshold derived from current accel frequency, so changing ODR also rewrites the stored event threshold.

## `sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_buffer.c`
- Purpose: shared FIFO/buffer implementation for the ICM-426xx gyro+accel pair, including packet decode, watermark computation, enable/disable sequencing, FIFO reads, and parsed dispatch to sensor-specific consumers.
- Important symbols: `inv_icm42600_fifo_decode_packet()` understands 1-sensor and 2-sensor packet layouts and ODR flags; `inv_icm42600_buffer_update_watermark()` converts per-sensor requested watermarks into a single FIFO byte threshold and tracks effective gyro/accel watermarks; `inv_icm42600_buffer_ops` drives IIO buffer lifecycle.
- Dependencies/integration: called by both accel and gyro IIO devices, and by the core IRQ thread when FIFO threshold fires. Timestamp alignment is delegated to `inv_sensors_timestamp_*` helpers before calling sensor-specific FIFO parsers.
- Risks/study notes: watermark logic is subtle because FIFO latency must satisfy both sensors simultaneously. The code assumes usable period relationships between supported ODRs and explicitly notes that 500 Hz is exceptional, so this arithmetic deserves care when extending tables.

## `sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_buffer.h`
- Purpose: shared FIFO data structures and helper declarations for ICM-426xx.
- Important symbols: `struct inv_icm42600_fifo` stores enable bits, effective/requested watermarks, raw FIFO bytes, and decoded sample counts; `struct inv_icm42600_fifo_sensor_data` models one XYZ sample; inline helpers decode big-endian sample words and test the “all -32768 means invalid” sentinel.
- Dependencies/integration: consumed by core, accel, and the unseen gyro unit; sensor-enable bit definitions (`INV_ICM42600_SENSOR_*`) are used across FIFO and scan-mode logic.
- Risks/study notes: the FIFO raw buffer is oversized (`2080`) versus nominal 2 KiB to allow read/cache slack, which matters when reasoning about max reads.

## `sources/bpf-next/drivers/iio/imu/inv_icm42600/inv_icm42600_core.c`
- Purpose: common device core for ICM-426xx variants, handling regmap setup policy, chip identification/reset, shared config writes, IRQ processing, FIFO dispatch, regulator/power management, and creation of separate gyro/accel IIO devices.
- Important symbols: `inv_icm42600_regmap_config` and `inv_icm42600_spi_regmap_config` define banked regmap access and SPI single-write constraints; `inv_icm42600_hw[]` maps whoami values to chip names and default configs; `inv_icm42600_set_{accel,gyro,temp}_conf()` and `inv_icm42600_set_pwr_mgmt0()` are the central configuration/power helpers.
- Dependencies/integration: uses regulators `vdd` and `vddio`, mount matrix properties, shared FIFO helpers, unseen gyro/temp/bus units, and installs IRQ handlers that timestamp in the hard IRQ and do FIFO/event work in the thread. `inv_icm42600_core_probe()` is the transport-facing entrypoint and exports PM ops for bus drivers.
- Risks/study notes: runtime/system PM is nontrivial because accel WoM/APEX can keep wake capability alive while the rest of the chip sleeps. The split between hard IRQ timestamp capture and threaded FIFO parse is deliberate and should be preserved if behavior is modified.
