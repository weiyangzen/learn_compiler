## `sources/bpf-next/drivers/iio/accel/kxsd9-spi.c`
Purpose: SPI transport wrapper for the Kionix KXSD9 IIO accelerometer core.

- `kxsd9_spi_probe()` forces `SPI_MODE_0`, builds an 8-bit/8-bit regmap with `.max_register = 0x0e`, then delegates to `kxsd9_common_probe()` with the SPI device ID name.
- `kxsd9_spi_remove()` is transport-thin and forwards teardown to `kxsd9_common_remove()`.
- Integration points: `spi_device_id`, OF match table (`"kionix,kxsd9"`), and PM hooks via `pm_ptr(&kxsd9_dev_pm_ops)`.
- Dependencies: Linux SPI core, regmap SPI backend, exported core symbols from `kxsd9.c`/`kxsd9.h`.
- Risk: probe dereferences `spi_get_device_id(spi)->name`; OF-only probe paths depend on that being populated by core matching behavior.
- Study note: this file contains no sensor semantics; all runtime PM, buffering, scaling, and channel handling live in the shared core.

## `sources/bpf-next/drivers/iio/accel/kxsd9.c`
Purpose: shared KXSD9 accelerometer implementation exposing raw XYZ/AUX readings, scale/offset controls, triggered buffer support, mount matrix, regulators, and runtime PM.

- State is in `struct kxsd9_state`: `regmap`, `device`, mount matrix, two regulators (`vdd`, `iovdd`), cached `scale`.
- Channel model: 3 accel channels plus 1 AUX voltage channel and soft timestamp; accel samples are 12-bit unsigned packed in BE16 with `shift = 4`.
- Key data paths:
  - `kxsd9_read_raw()` reads bulk register data, returns raw/offset/scale.
  - `kxsd9_write_raw()` only supports scale changes.
  - `kxsd9_trigger_handler()` bulk-reads X/Y/Z/AUX into a packed buffer and pushes with timestamp.
- Power management:
  - `kxsd9_power_up()` enables regulators, writes `CTRL_B/CTRL_C`, sleeps 20 ms.
  - `kxsd9_power_down()` clears enable bit, then disables regulators.
  - runtime PM ops are exported with `EXPORT_NS_RUNTIME_DEV_PM_OPS`.
- Integration role: `kxsd9_common_probe()` allocates the IIO device, reads mount matrix, acquires regulators, sets defaults, installs triggered buffer, registers the device, and enables autosuspend. Transport drivers only supply regmap/name.
- Risks:
  - `kxsd9_common_probe()` calls `kxsd9_power_up(st);` without checking its return value.
  - `pm_runtime_get_sync()` return values are ignored in read/write/buffer paths; failures do not abort subsequent register I/O.
  - `read_raw(scale)` reads hardware register even though `st->scale` is cached for power-down scenarios; behavior depends on PM having resumed correctly.
- Study note: `kxsd9_micro_scales[]` is intentionally reverse-ordered to match full-scale bit values.

## `sources/bpf-next/drivers/iio/accel/kxsd9.h`
Purpose: shared KXSD9 core interface between transport wrappers and the core driver.

- Declares `kxsd9_common_probe()`, `kxsd9_common_remove()`, and exported PM ops `kxsd9_dev_pm_ops`.
- Defines `KXSD9_STATE_RX_SIZE` and `KXSD9_STATE_TX_SIZE`, though this subset does not show active use.
- Dependencies: `<linux/device.h>`, `<linux/kernel.h>`, plus `struct regmap` usage via the probe prototype.
- Integration role: ABI boundary for SPI/I2C-style frontends and namespace-import users.
- Study note: tiny header; most protocol/register knowledge is intentionally kept in `kxsd9.c`.

## `sources/bpf-next/drivers/iio/accel/mc3230.c`
Purpose: I2C IIO driver for mCube MC3230 and MC3510C low-resolution accelerometers.

- `struct mc3230_chip_info` encodes model-specific identity (`chip_id`, `product_code`) and fixed scale; two variants are compiled in.
- Raw path uses `i2c_smbus_read_byte_data()` per axis and `sign_extend32(ret, 7)` for 8-bit signed samples.
- `mc3230_set_opcon()` edits the MODE register’s `OPCON` bits to switch between `WAKE` and `STANDBY`.
- Probe flow: fetch match data, optionally log chip/product mismatches, allocate IIO device, wake sensor, read mount matrix, register device.
- PM: simple system sleep hooks call `mc3230_set_opcon()` to enter standby or wake.
- Integration role: standalone direct-mode driver with no buffer or trigger support.
- Risks:
  - chip/product ID mismatches only log via `dev_info()` and do not abort probe.
  - no locking around register accesses; acceptable for this simple direct-mode pattern but worth noting.
- Study note: scale units differ by model and are exposed as `IIO_VAL_INT_PLUS_NANO`.

## `sources/bpf-next/drivers/iio/accel/mma7455.h`
Purpose: public core interface for MMA7455/MMA7456 transport drivers.

- Exposes `mma7455_core_regmap`, `mma7455_core_probe()`, and `mma7455_core_remove()`.
- Integration role: lets both I2C and SPI wrappers share one regmap-based core implementation.
- Dependencies: relies on external regmap and device definitions; no include guard issues beyond standard header pattern.
- Study note: name suggests “MMA7455L core”; wrappers pass bus-specific names.

## `sources/bpf-next/drivers/iio/accel/mma7455_core.c`
Purpose: shared IIO core for Freescale MMA7455L/MMA7456 3-axis accelerometers with triggered buffer support.

- Core register model:
  - WHOAMI check against `0x55`.
  - measurement mode via `MCTL`.
  - sample frequency via `CTL1.DFBW` mapped to exposed values `125` and `250`.
- Channels: 3 signed 10-bit accel channels plus soft timestamp; single fixed scale `153229` micro m/s².
- Data path:
  - `mma7455_drdy()` polls `STATUS.DRDY` up to 3 times with 20 ms sleeps.
  - `mma7455_read_raw()` blocks if buffer enabled, then reads LE16 and sign-extends.
  - trigger handler waits for DRDY, bulk-reads XYZ, pushes buffered sample.
- Probe flow: verify WHOAMI, allocate IIO device, set measurement mode, setup triggered buffer, register device.
- Integration role: transport-agnostic logic exported under namespace `IIO_MMA7455`.
- Risks:
  - `regmap_write()` setting `MCTL_MODE_MEASURE` in probe and `MCTL_MODE_STANDBY` in remove ignores return codes.
  - no PM support; device is kept measuring for lifetime after probe.
- Study note: buffer reads raw device format directly; userspace sees the scan layout described in `scan_type`.

## `sources/bpf-next/drivers/iio/accel/mma7455_i2c.c`
Purpose: I2C transport frontend for the MMA7455 core.

- `mma7455_i2c_probe()` creates regmap via `devm_regmap_init_i2c()`, derives optional device name from `i2c_device_id`, then calls `mma7455_core_probe()`.
- `mma7455_i2c_remove()` simply delegates to the core.
- Match tables support both `"mma7455"` and `"mma7456"` on I2C and DT (`"fsl,mma7455"`, `"fsl,mma7456"`).
- Integration role: thin bus wrapper plus module metadata and namespace import.
- Risk: if probe is not ID-based, `name` can remain `NULL`; core accepts it, but resulting `indio_dev->name` may depend on bus matching behavior.
- Study note: regmap config is centrally owned by the core header.

## `sources/bpf-next/drivers/iio/accel/mma7455_spi.c`
Purpose: SPI transport frontend for the MMA7455 core.

- `mma7455_spi_probe()` creates SPI regmap from `mma7455_core_regmap` and passes `id->name` into the shared probe.
- Remove path delegates to `mma7455_core_remove()`.
- SPI ID table supports `"mma7455"` and `"mma7456"`; there is no OF match table in this file.
- Integration role: bus glue only; all semantics are in `mma7455_core.c`.
- Risk: assumes `spi_get_device_id(spi)` is non-NULL and uses `id->name` unconditionally.
- Study note: transport symmetry with the I2C wrapper is high, except naming and match style.

## `sources/bpf-next/drivers/iio/accel/mma7660.c`
Purpose: I2C IIO driver for the Freescale MMA7660FC 6-bit accelerometer.

- State includes `client`, mutex-protected mode tracking, and mount matrix.
- Raw path uses `mma7660_read_accel()`, which retries reads while the sensor’s `ALERT` bit indicates simultaneous register update; values are sign-extended from 6 bits.
- Exposed interface: 3 accel channels, one fixed scale (`467142857` nano m/s²), direct mode only.
- Mode control:
  - `mma7660_set_mode()` edits MODE register to ACTIVE or STANDBY and caches current mode.
  - Probe switches to ACTIVE before registration; remove/suspend returns to STANDBY.
- Integration role: simple direct-read driver with ACPI, OF, and I2C matching.
- Risks:
  - no runtime PM/autosuspend; only system sleep/remove transitions reduce power.
  - mode/read sequencing is mutex-protected, but raw reads do not explicitly verify ACTIVE mode beyond probe-time state.
- Study note: retry-on-alert behavior is the main device-specific quirk.

## `sources/bpf-next/drivers/iio/accel/mma8452.c`
Purpose: full-featured I2C driver for the MMA8451/8452/8453, MMA8652/8653, and FXLS8471 families, with raw data, configurable scale/ODR/HPF/oversampling, calibration bias, triggered buffers, IRQs, event delivery, regulators, and runtime PM.

- Core abstraction is `struct mma_chip_info`: per-model `chip_id`, channel table, scale matrix, and supported interrupt/event mask set.
- Channels differ by model bit width and event capability; macros generate accel channels plus freefall pseudo-channel and timestamp.
- Data/config paths:
  - `mma8452_read_raw()` handles raw samples, scale, sample frequency, bias, HPF frequency, oversampling ratio.
  - `mma8452_write_raw()` updates these settings through standby-safe `mma8452_change_config()`.
  - extensive lookup tables drive valid ODR, HPF cutoff, and oversampling combinations.
- Event system:
  - freefall and transient/motion events are abstracted through `mma8452_event_regs`.
  - IRQ handler multiplexes DRDY, FF/MT, and transient sources and pushes IIO events.
  - event config/value APIs manipulate threshold, period, HPF-bypass, and enable bits.
- Buffer/trigger support:
  - optional hardware IRQ creates an IIO trigger.
  - triggered buffer handler bulk-reads XYZ into a BE16 timestamp-aligned buffer.
- Power integration:
  - acquires `vdd`/`vddio` regulators.
  - runtime suspend puts device in standby then disables regulators; resume reenables regulators and waits one sample interval.
  - autosuspend delay is 2 seconds.
- Probe flow is dense: allocate IIO device, fetch chip info from match data, read mount matrix, enable regulators, verify WHO_AM_I, reset chip, program defaults, configure IRQ routing, setup trigger/buffer, enable runtime PM, register IIO device, then force freefall mode off.
- Risks:
  - many I2C reads/writes occur outside a single transaction; state can drift if userspace toggles settings concurrently without taking direct-mode claim.
  - `mma8452_write_event_config()` calls runtime PM helper before returning from branches; some error/return paths do not obviously balance the PM reference when `state` is true vs false.
  - `mma8452_change_config()` restores ACTIVE state after writes, but failures after forcing standby can leave mode changed.
- Study note: this is the most feature-rich file in the subset; the register-table-driven event handling is the key structure to understand first.

## `sources/bpf-next/drivers/iio/accel/mma9551.c`
Purpose: I2C IIO frontend for the MMA9551L intelligent motion platform, combining accel reads with tilt/inclination processed channels and tilt-threshold events.

- Depends heavily on the shared mailbox/application API in `mma9551_core.*`.
- Exposed channels:
  - raw accel X/Y/Z via `MMA9551_ACCEL_CHANNEL`.
  - processed inclination X/Y/Z via `MMA9551_INCLI_CHANNEL`.
- `mma9551_read_incli_chan()` reads tilt application angle/quadrant registers and converts quadrant-coded angles into 0..360-style orientation values.
- Event model:
  - one rising `IIO_EV_TYPE_ROC` event per inclination axis.
  - `mma9551_config_incli_event()` maps tilt status bits to physical GPIO interrupt pins through `mma9551_gpio_config()`.
  - event value is the tilt angle threshold in `MMA9551_TILT_CFG_REG`.
- Probe flow: choose name from I2C ID or ACPI, call `mma9551_init()` (version read + device enable), set up GPIO-backed IRQs for four lines, enable runtime PM/autosuspend, register IIO device.
- IRQ path identifies which GPIO fired, reads the corresponding tilt angle register to clear firmware-side status, then pushes an inclination event.
- Risks:
  - power management and GPIO event enablement are interleaved; failed GPIO setup after `set_power_state(true)` paths rely on caller cleanup.
  - fourth IRQ line is requested but unused except for warning if triggered.
- Study note: this driver is not a raw sensor-register driver; it is an application/firmware client layered on the MMA9551 mailbox protocol.

## `sources/bpf-next/drivers/iio/accel/mma9551_core.c`
Purpose: shared mailbox transport and firmware-application helper library for MMA955x intelligent sensor parts.

- Central primitive is `mma9551_transfer()`, which writes a mailbox command request and polls response mailboxes until `COCO` is set, then validates app ID, error code, and returned length.
- The file exports a broad API under namespace `IIO_MMA9551`:
  - config/status byte and word read/write helpers
  - bulk word read/write helpers
  - masked config updates
  - GPIO-to-application bit routing
  - version readout
  - device/runtime power state helpers
  - accelerometer channel/scaling helpers
  - application reset
- Important protocol details:
  - offsets are 12-bit.
  - data is mostly big-endian on the wire for word accesses.
  - callers must provide locking; comments explicitly document that no internal serialization is performed.
- Integration role: shared substrate for both `mma9551.c` and `mma9553.c`; these higher-level drivers never speak raw mailbox format directly.
- Risks:
  - `i2c_transfer()` positive short-transfer counts are not explicitly validated against expected message count.
  - helper APIs assume callers obey lock requirements; misuse would create cross-application mailbox races.
- Study note: understanding `mma9551_transfer()` and the application IDs from the header is prerequisite for either higher-level driver.

## `sources/bpf-next/drivers/iio/accel/mma9551_core.h`
Purpose: shared MMA9551/MMA9553 header describing application IDs, GPIO numbering, common accel channel macro, autosuspend delay, and exported helper prototypes.

- Defines application IDs for VERSION, GPIO, AFE, TILT, SLEEP_WAKE, PEDOMETER, RSC, and `NONE`.
- `MMA9551_ACCEL_CHANNEL(axis)` standardizes accel channel declarations reused by both frontend drivers.
- Declares all mailbox/helper APIs from `mma9551_core.c`.
- Integration role: stable internal API boundary for MMA955x family drivers using namespace `IIO_MMA9551`.
- Study note: `MMA9551_RSC_PED` shows reset control is application-bitmask based, not simple register-index based.

## `sources/bpf-next/drivers/iio/accel/mma9553.c`
Purpose: I2C IIO driver for the MMA9553L pedometer firmware application, exposing step count, distance, speed, calories, activity state, accel channels, configuration knobs, and step/activity events.

- State tracks cached pedometer configuration words, per-event enable flags, GPIO bit mapping, step counter enable state, last step count/activity, and IRQ timestamp.
- Config register helpers:
  - `mma9553_get_bits()` / `mma9553_set_bits()` isolate packed fields.
  - `mma9553_set_config()` writes one config field, then reinitializes pedometer configuration by toggling `CONFIG` bit and polling for completion.
- Reading:
  - processed step count/distance/activity use pedometer status registers.
  - raw speed/calories are exposed with unit conversions through scale.
  - raw accel delegates to `mma9551_read_accel_chan()`.
- Writable controls include enable, height, weight, debounce count/time, speed integration period, step-event coalescing, activity threshold period, and enum-based `calibgender`.
- Event model:
  - step change event (`IIO_STEPS`, direction none).
  - rising/falling activity threshold events for still/walking/jogging/running.
  - `mma9553_conf_gpio()` dynamically chooses which pedometer status bit drives the single GPIO interrupt depending on enabled event mix.
- Probe flow: initialize event table, call `mma9553_init()` (version read, pedometer config read, GPIO reset, app reset, config defaults, device enable), request threaded IRQ if present, enable runtime PM, register IIO device.
- Risks:
  - many features only work if either step counting or at least one event keeps firmware powered; otherwise `mma9553_read_status_word()` returns `-EINVAL`.
  - `mma9553_conf_gpio()` changes interrupt source based on enabled events, so event behavior is stateful and multiplexed through one pin.
- Study note: this is a firmware-application client, not direct pedometer DSP logic in kernel code.

## `sources/bpf-next/drivers/iio/accel/msa311.c`
Purpose: modern regmap-field-based I2C driver for MEMSensing MSA311 with scale/ODR control, runtime PM, optional NEW_DATA IRQ trigger, and triggered buffering.

- Register access is heavily table-driven:
  - `enum msa311_fields` plus `msa311_reg_fields[]` define bitfield layout.
  - regmap access tables mark read-only, write-only, and volatile regions.
  - `msa311_regmap_init()` allocates `regmap_field` handles for each field.
- Channels: signed 12-bit XYZ accel plus timestamp; both scale and sampling frequency expose availability lists via `read_avail`.
- Core helpers:
  - `msa311_get_odr()` normalizes 1000 Hz aliases.
  - `msa311_set_odr()` currently only accepts ODRs in NORMAL mode and rejects others.
  - `msa311_set_pwr_mode()` manages NORMAL/SUSPEND transitions and waits for fresh data after resume.
  - `msa311_get_axis()` reads one axis from sparse register layout.
- Data path:
  - direct raw reads use runtime PM + direct-mode claim.
  - buffer path iterates active scan channels and bulk-reads each axis into a timestamped buffer.
- Interrupt path:
  - optional device IRQ requests a threaded handler.
  - handler only checks whether NEW_DATA interrupt is enabled in software, then polls nested trigger.
  - trigger state toggles `F_NEW_DATA_INT_EN`.
- Probe flow: regmap init, regulator enable, part ID read, soft reset, power on, install devm powerdown action, enable runtime PM/autosuspend, chip init defaults, buffer setup, optional trigger/IRQ setup, register device.
- Risks:
  - `msa311_set_odr()` sets `good_odr = false` for all non-NORMAL modes, so low-power-specific ODR support described in comments is effectively unavailable.
  - `msa311_write_scale()` returns `0` when `val` is nonzero instead of `-EINVAL`, which can falsely report success.
  - buffer thread packs active channels sequentially rather than by `scan_index`; correctness depends on active-channel iteration matching scan order.
- Study note: this file is a good example of newer regmap-field style compared with older raw-I2C drivers nearby.

## `sources/bpf-next/drivers/iio/accel/mxc4005.c`
Purpose: I2C driver for MEMSIC MXC4005/MXC6655 3-axis accelerometers with optional data-ready trigger and suspend/resume state restore.

- Regmap is custom-gated with explicit readable/writeable callbacks; scan data is BE16 with 12 real bits and `shift = 4`.
- Exposed interface: raw XYZ, writable scale across 2G/4G/8G, mount matrix, triggered buffer, optional IRQ-backed trigger.
- Key helpers:
  - `mxc4005_read_xyz()` bulk-reads all axes into a timestamp-aligned scan struct.
  - `mxc4005_read_scale()` and `mxc4005_set_scale()` operate on `CONTROL.FSR`.
  - `mxc4005_clr_intr()` acknowledges DRDY.
- Trigger support:
  - buffer handler reads XYZ and pushes with poll timestamp.
  - custom trigger ops toggle `INT_MASK1.DRDYE` and re-enable by clearing interrupt.
- Probe flow: alloc device/regmap, reset/init chip, read ACPI or DT mount matrix, setup triggered buffer, optionally allocate/register trigger and IRQ, then register IIO device.
- PM: suspend caches control register; resume resets chip and restores control and interrupt masks.
- Risks:
  - no runtime PM; sensor remains powered/configured except during system sleep.
  - trigger enable state is mirrored in software (`trigger_enabled`) but not otherwise used for defensive checks.
- Study note: ACPI mount-matrix handling prefers `ROTM` via `iio_read_acpi_mount_matrix()` before generic mount matrix parsing.

## `sources/bpf-next/drivers/iio/accel/mxc6255.c`
Purpose: minimal I2C IIO driver for MXC6255/MXC6225 2-axis accelerometers.

- Only two accel channels (`X`, `Y`) are exposed; no Z, no buffering, no events, no PM hooks.
- Raw path reads one byte via regmap and sign-extends 8-bit signed samples.
- Scale is fixed at `153829` micro m/s² for the sole ±2G range.
- Probe flow: allocate IIO device, init regmap, read chip ID, verify lower 5 bits equal `0x05`, register device.
- Integration role: straightforward direct-mode driver with ACPI/I2C matching.
- Risks:
  - chip ID match masks off upper bits, so variants sharing low 5 bits would pass.
  - no mount-matrix/orientation support in this file.
- Study note: simplest driver in the subset; useful as a baseline for pure direct-regmap IIO structure.

## `sources/bpf-next/drivers/iio/accel/sca3000.c`
Purpose: SPI driver for VTI SCA3000 accelerometers, including raw accel/temp reads, low-pass mode switching, sampling-frequency control, motion/freefall events, and hardware FIFO-backed ring buffering.

- Variant handling is via `struct sca3000_chip_info`, which captures scale, temp support, per-mode sample/3dB frequencies, and nonlinear motion-threshold lookup tables.
- Low-level SPI helpers:
  - `sca3000_write_reg()`, `sca3000_read_data_short()`, `sca3000_read_data()`.
  - special lock/unlock flow for protected control registers through `CTRL_SEL`, `CTRL_DATA`, and triple-write unlock sequence.
- Channels:
  - XYZ accel always present.
  - optional temp channel.
  - fake accel pseudo-channels carry event specs for freefall / motion detection.
- Raw/config interface:
  - raw accel/temp reads.
  - per-device scale, temp offset/scale.
  - sample frequency depends on current measurement mode plus buffer divider.
  - writable low-pass 3dB frequency selects measurement mode.
- Event handling:
  - motion thresholds are encoded nonlinearly using chip-specific tables.
  - event config toggles freefall or motion-detection mode; motion detection suspends normal acceleration acquisition.
  - IRQ handler multiplexes ring-buffer and event interrupts.
- Buffering:
  - devm kfifo buffer is used on the IIO side, but hardware ring/FIFO is separately enabled on chip.
  - preenable/postdisable manage chip ring mode and interrupt mask.
  - ring interrupt path reads `BUF_COUNT`, drains ring samples, and pushes them.
- Probe flow: allocate device, assign variant via match data, setup kfifo buffer, request IRQ if present, call `sca3000_clean_setup()`, print revision, install cleanup action to stop interrupts, register IIO device.
- Risks:
  - `sca3000_write_raw_samp_freq()` has a logic bug: the `if (val == base_freq / 2)` is followed by a separate `if (...) else if (...)`, so `base_freq/2` likely falls into the `else if (val != base_freq)` rejection path.
  - motion-detection mode and normal raw-read mode are mutually exclusive; userspace can hit `-EBUSY` when motion detection is enabled.
  - many operations depend on protected-register unlock sequencing; failures there can leave state partially updated.
- Study note: this is the most protocol-heavy SPI driver in the subset, with both protected-register indirection and a hardware FIFO path.
