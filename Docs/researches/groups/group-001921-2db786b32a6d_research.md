## `sources/bpf-next/drivers/iio/accel/adxl367.c`
- Core IIO driver for the ADXL367 accelerometer family subset shown here: owns register map definitions, device state (`struct adxl367_state`), channel/event/FIFO descriptions, IRQ handling, and the exported `adxl367_probe()` setup path.
- Key mechanics: most reconfiguration paths force standby via `adxl367_set_measure_en(false)` before touching range/ODR/activity/FIFO registers, then re-enable measurement; scan-mask to FIFO-format mapping is encoded by `adxl367_fifo_formats[]` plus `adxl367_channel_masks[]`; transport-specific FIFO reads are delegated through `struct adxl367_ops->read_fifo`.
- IIO integration is full-featured: direct reads (`read_raw`), writable ODR/range, threshold events, hwfifo watermark sysfs, buffered capture via `devm_iio_kfifo_buffer_setup_ext()`, and threaded IRQ delivery through `adxl367_irq_handler()`.
- Risks/study notes: `adxl367_events[]` advertises `IIO_EV_TYPE_MAG_REFERENCED` while pushed events use `IIO_EV_TYPE_THRESH`, so event metadata vs runtime event code is visibly inconsistent; FIFO interrupt handling keys off `ADXL367_STATUS_FIFO_FULL_MASK` even though the enabled interrupt bit is named watermark; several setters leave the device in standby if a later write fails because there is no unwind path.

## `sources/bpf-next/drivers/iio/accel/adxl367.h`
- Small transport/core contract header for the ADXL367 stack.
- Important symbols: `struct adxl367_ops` currently exposes only `read_fifo()`, and `adxl367_probe()` takes `device`, `ops`, transport-private `context`, `regmap`, and IRQ.
- Integration role: lets I2C/SPI frontends share one core without duplicating IIO logic; binary interface is narrow and FIFO-centric.
- Study note: any new bus backend must satisfy FIFO semantics exactly as the core expects, including big-endian `__be16` sample layout.

## `sources/bpf-next/drivers/iio/accel/adxl367_i2c.c`
- I2C transport wrapper around the ADXL367 core.
- Important pieces: `adxl367_readable_noinc_reg()` marks FIFO register `0x18` as no-increment readable, `adxl367_i2c_read_fifo()` uses `regmap_noinc_read()`, and `adxl367_i2c_regmap_config` is plain 8-bit register/8-bit value regmap.
- Integration role: allocates a tiny `adxl367_i2c_state`, creates the regmap with `devm_regmap_init_i2c()`, and forwards into `adxl367_probe()` with `adxl367_i2c_ops`; OF and I2C ID tables both bind `"adi,adxl367"` / `"adxl367"`.
- Risk/study note: all FIFO transport behavior depends on regmap no-increment correctness; there is no extra bus-side locking here, so concurrency assumptions are inherited from regmap plus the core mutexing.

## `sources/bpf-next/drivers/iio/accel/adxl367_spi.c`
- SPI transport wrapper for ADXL367 with a custom regmap bus.
- Important symbols: command bytes `0x0A/0x0B/0x0D`, `struct adxl367_spi_state` prebuilds three `spi_message` templates (reg write, reg read, FIFO read), and DMA-sensitive command buffers are cache-line aligned where needed.
- Integration role: regmap accesses route through `adxl367_read()`/`adxl367_write()`, FIFO streaming routes through `adxl367_read_fifo()`, and `adxl367_spi_probe()` wires that into the common `adxl367_probe()`.
- Risks/study notes: the transport mutates shared `spi_transfer` descriptors on each call, so correctness relies on serialized access from the higher layers/regmap; this file is optimized for low per-transfer setup cost, which matters for buffered FIFO reads.

## `sources/bpf-next/drivers/iio/accel/adxl372.c`
- Core IIO driver for ADXL371/ADXL372: register definitions, chip-variant tables, channel/event definitions, FIFO/trigger support, interrupt handling, and exported `adxl372_probe()`.
- Key structures/config: `struct adxl372_chip_info` distinguishes 371 vs 372 timings and FIFO support; `struct adxl372_state` caches ODR/bandwidth/FIFO/event state; event programming uses per-axis threshold registers and common activity/inactivity timers; buffered mode uses triggered buffers, optional IIO triggers, and `regmap_noinc_read()` from `ADXL372_FIFO_DATA`.
- Integration role: `adxl372_setup()` initializes thresholds, looped activity mode, max ODR/bandwidth, and measurement mode; `adxl372_buffer_setup()` conditionally exposes FIFO and triggers only on FIFO-capable parts; `adxl371_chip_info` disables FIFO because of the noted silicon erratum.
- Risks/study notes: `adxl372_get_status()` masks `status2` with `0x0F`, but the ACT/INACT bits are defined as bits 5 and 4, so `adxl372_push_event()` appears unable to observe them; `write_raw()` changes hardware without `iio_device_claim_direct()`, unlike some sibling drivers; several sysfs helpers use `sprintf()` rather than `sysfs_emit()`.

## `sources/bpf-next/drivers/iio/accel/adxl372.h`
- Shared header for the ADXL371/372 core and bus drivers.
- Important symbols: `ADXL372_REVID`, `struct adxl372_chip_info`, exported chip descriptors `adxl371_chip_info` / `adxl372_chip_info`, `adxl372_probe()`, and `adxl372_readable_noinc_reg()`.
- Integration role: transports pass a variant-specific `chip_info` into the common probe, letting one core support multiple part behaviors.
- Study note: `chip_info` is the main compatibility surface here; differences in ODR tables, timer scaling, max ODR, and FIFO capability all flow from it.

## `sources/bpf-next/drivers/iio/accel/adxl372_i2c.c`
- I2C frontend for ADXL371/372.
- Important mechanics: creates an 8-bit regmap, reuses `adxl372_readable_noinc_reg()` for FIFO, looks up variant data with `i2c_get_match_data()`, and checks `ADXL372_REVID` to warn about pre-revision-3 I2C silicon.
- Integration role: the only transport-specific logic beyond regmap setup is the revision warning; everything else is delegated to `adxl372_probe()`.
- Risk/study note: the revision warning is advisory only, so broken early-revision behavior is not mitigated in code.

## `sources/bpf-next/drivers/iio/accel/adxl372_spi.c`
- SPI frontend for ADXL371/372.
- Important symbols: SPI regmap uses 7-bit register addresses plus one pad bit and `BIT(0)` as the read flag; variant selection comes from `spi_get_device_match_data()`.
- Integration role: very thin wrapper that builds a regmap with `devm_regmap_init_spi()` and enters the common `adxl372_probe()`.
- Study note: unlike ADXL367 SPI, this variant can use stock regmap-SPI wiring, so transport complexity is pushed into regmap instead of local message templates.

## `sources/bpf-next/drivers/iio/accel/adxl380.c`
- Large core driver for ADXL318/319/380/382 parts, covering accel/temp channels, calibration bias, programmable ODR/range/LPF/HPF, activity/inactivity, tap gestures, FIFO buffering, IRQ routing, and exported `adxl380_probe()`.
- Important symbols/config: `struct adxl380_chip_info` binds per-part scale tables, ODR tables, temperature offsets, low-power capability, and the `iio_info` to expose; `struct adxl380_state` caches thresholds/tap timings/filter lookup tables/IRQ map; low-power motion detection is coupled to ODR selection in `adxl380_set_measure_en()`.
- Integration role: `adxl380_setup()` validates chip identity using several registers, resets the part, enables channels, configures FIFO mode and act/inact axes, resolves firmware-named IRQs (`INT0`/`INT1`), precomputes LPF/HPF availability tables, and enters measurement mode; buffered capture uses kfifo plus a threaded IRQ handler.
- Risks/study notes: tap configuration stores only one active tap axis globally (`tap_axis_en`), so enabling tap events on different axes overwrites prior selection; many setters transition through standby with no rollback if a trailing write fails; feature exposure differs by part because `adxl318_info` omits event callbacks even though the common file contains the event logic.

## `sources/bpf-next/drivers/iio/accel/adxl380.h`
- Shared interface for the ADXL318/319/380/382 family.
- Important symbols: `enum adxl380_odr`, `struct adxl380_chip_info`, exported chip descriptors for all four variants, `adxl380_probe()`, and `adxl380_readable_noinc_reg()`.
- Integration role: bus frontends select the appropriate chip descriptor and pass it into the common probe; the chip descriptor also decides which `iio_info` table is exposed.
- Study note: this header is effectively the variant ABI for the family; differences are data-driven rather than split into separate core files.

## `sources/bpf-next/drivers/iio/accel/adxl380_i2c.c`
- I2C transport wrapper for ADXL380-family parts.
- Important configuration: 8-bit regmap with `adxl380_readable_noinc_reg()` for FIFO; match tables cover `adxl318`, `adxl319`, `adxl380`, and `adxl382`.
- Integration role: fetches `chip_data` from match data, initializes I2C regmap, then delegates everything to `adxl380_probe()`.
- Study note: feature differentiation lives entirely in the chip descriptor, not in the bus glue.

## `sources/bpf-next/drivers/iio/accel/adxl380_spi.c`
- SPI transport wrapper for ADXL380-family parts.
- Important configuration: stock regmap-SPI with 7 register bits, 1 pad bit, read flag `BIT(0)`, and no-increment FIFO reads.
- Integration role: obtains variant data from SPI match tables and forwards to `adxl380_probe()`.
- Study note: like the I2C wrapper, this file is intentionally minimal because the common core owns all functional behavior.

## `sources/bpf-next/drivers/iio/accel/bma180.c`
- Monolithic I2C-only IIO driver covering several Bosch parts (`BMA023`, `BMA150`, `BMA180`, `BMA250`) through a per-part descriptor table `struct bma180_part_info`.
- Important symbols/config: the part table binds channel layouts, scale/bandwidth tables, register bit layouts, reset/sleep/power-mode behavior, and per-part `chip_config()` / `chip_disable()` callbacks; data flow uses raw SMBus helpers rather than regmap; optional IRQ support adds an IIO trigger plus triggered buffer.
- Integration role: `bma180_probe()` powers regulators manually, applies per-part configuration, loads mount-matrix data, registers optional trigger/buffer, and exposes shared `bma180_info`; suspend/resume only toggle sleep state.
- Risks/study notes: this is older-style code with manual resource lifecycle instead of `devm_*` IIO registration; `bma180_set_bits()` computes `reg_val` before checking read errors; buffered/triggered paths and probe/remove error handling are more fragile than the newer regmap-based drivers.

## `sources/bpf-next/drivers/iio/accel/bma220.h`
- Shared declarations for the BMA220 transport and core files.
- Important symbols: watchdog register definitions (`BMA220_REG_WDT`, `BMA220_WDT_*`), exported regmap configs for I2C/SPI, exported PM ops, and `bma220_common_probe()`.
- Integration role: establishes the small public surface used by the two bus drivers.
- Study note: the header is intentionally narrow because almost all logic lives in `bma220_core.c`.

## `sources/bpf-next/drivers/iio/accel/bma220_core.c`
- Common BMA220 core: regmap configs, raw accel/scale/filter support, triggered-buffer plumbing, IRQ handling, power/reset sequencing, PM callbacks, and exported `bma220_common_probe()`.
- Important mechanics: SPI and I2C regmaps differ because I2C register addresses are shifted (`reg_shift = -1`); `struct bma220_data` caches filter/range indexes and owns the scan buffer; direct configuration is just range plus LPF writes, with scale/frequency availability exported through static tables.
- Integration role: `bma220_init()` enables regulators, reads chip ID, powers on, and performs reset; optional IRQs create an IIO trigger whose state toggles `BMA220_INT_EN_DRDY_MSK`; the threaded buffer handler bulk-reads X/Y/Z and timestamps samples.
- Risks/study notes: `bma220_suspend()`/`resume()` fetch `dev_get_drvdata(dev)`, but this file never explicitly stores `indio_dev` in driver data; `devm_iio_triggered_buffer_setup()` logs failures but does not return immediately, so probe can continue after buffer setup failure; `bma220_read_raw()` maps regmap read failure to `-EINVAL` instead of propagating the real error.

## `sources/bpf-next/drivers/iio/accel/bma220_i2c.c`
- I2C-specific BMA220 frontend.
- Important behavior: builds regmap from `bma220_i2c_regmap_config`, delegates to `bma220_common_probe()`, then programs the watchdog via `bma220_set_wdt(regmap, BMA220_WDT_1MS)`.
- Integration role: binds OF/I2C ID `"bosch,bma220"` / `"bma220"` and reuses the common PM ops.
- Study note: the I2C path alone touches the watchdog, which is relevant when comparing runtime behavior against SPI.

## `sources/bpf-next/drivers/iio/accel/bma220_spi.c`
- SPI-specific BMA220 frontend.
- Important configuration: straightforward `devm_regmap_init_spi()` with the exported SPI regmap config; includes ACPI, OF, and SPI match tables.
- Integration role: thin wrapper that only instantiates regmap and calls `bma220_common_probe()`, while also reusing shared PM ops.
- Study note: unlike I2C, no watchdog setup occurs here.

## `sources/bpf-next/drivers/iio/accel/bma400.h`
- Shared register/bitfield namespace and probe declaration for the BMA400 family.
- Important symbols: chip ID/constants, accel/temp/FIFO/step/event register map, generic interrupt register builder macros, tap configuration masks, scale constants (`BMA400_ACC_SCALE_MIN/MAX`), exported `bma400_regmap_config`, and `bma400_probe()`.
- Integration role: this header is the common hardware description used by both bus frontends and the core driver; it defines the on-wire ABI the rest of the stack interprets.
- Study note: some `INT_STAT1` masks are defined above bit 7 because the core reads adjacent status registers into multi-byte values and interprets them as a combined word.

## `sources/bpf-next/drivers/iio/accel/bma400_core.c`
- Full BMA400 core driver with accel/temp/steps/activity channels, runtime-generated availability tables, generic motion events, single/double-tap events, data-ready trigger support, and threaded IRQ handling.
- Important symbols/config: `struct bma400_data` caches power mode, sample frequency, OSR, scale, event-enable state, and a DMA-aligned buffer; `bma400_genintr_info` maps IIO rising/falling events to GEN1/GEN2 hardware engines; `bma400_init_tables()` fills the exported availability arrays at runtime from datasheet formulas.
- Integration role: `bma400_init()` enables regulators, validates chip ID, forces normal mode, initializes cached ODR/OSR/scale, and configures INT1/open-drain plus filter source; `bma400_probe()` adds mount-matrix support, optional trigger+IRQ handling, triggered buffers, and final device registration.
- Risks/study notes: `bma400_read_avail()` exposes oversampling ratio as `IIO_AVAIL_RANGE` using `{0, 1, 3}`, which encodes a range that appears to include unsupported `2`; enabling generic motion events rewrites default threshold/duration registers, so previously tuned values may be overwritten; interrupt-engine overrun forcibly clears advanced interrupt configuration via `bma400_disable_adv_interrupt()`.

## `sources/bpf-next/drivers/iio/accel/bma400_i2c.c`
- I2C frontend for BMA400.
- Important behavior: creates a regmap from exported `bma400_regmap_config`, identifies the device name from the I2C ID table, and forwards probe into `bma400_probe()`.
- Integration role: binds the common core to the `"bosch,bma400"` I2C device with minimal transport-specific logic.
- Study note: unlike the SPI path, there is no bus warm-up read workaround here.

## `sources/bpf-next/drivers/iio/accel/bma400_spi.c`
- SPI frontend for BMA400 with a custom regmap bus.
- Important symbols: `bma400_regmap_spi_read()` handles the datasheet-mandated extra dummy byte on reads, `bma400_regmap_bus` caps raw reads at two bytes, and probe performs an early chip-ID read because the first SPI read may be garbage.
- Integration role: after the warm-up read and regmap creation, everything is delegated to `bma400_probe()`.
- Risks/study notes: the custom SPI regmap bus is ABI-relevant because read semantics differ from stock regmap-SPI; the explicit “first read may return garbage” workaround is central when debugging transport-level probe failures.
