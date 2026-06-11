## `sources/bpf-next/drivers/staging/greybus/sdio.c`
- Purpose: Greybus SDIO bridge implementing `mmc_host_ops` so Linux MMC requests are serialized over a Greybus connection.
- Key symbols: `struct gb_sdio_host` carries Greybus/MMC state, event queueing, transfer cancellation, and runtime-PM context; `gb_sdio_get_caps()` maps Greybus capability/OCR/frequency data into `mmc_host`; `gb_sdio_command()` and `gb_sdio_transfer()` translate MMC command/data phases into Greybus `COMMAND`/`TRANSFER` operations.
- Dependencies/integration: depends on Greybus core (`gb_connection_*`, `gb_operation_*`), `gbphy` runtime PM, and Linux MMC core (`mmc_add_host`, `mmc_request_done`, `mmc_detect_change`); probe allocates an MMC host, enables the Greybus connection, then registers the host.
- Risks/study notes: transfer splitting is constrained by Greybus payload size and assumes block-aligned chunks; cancellation is only via `MMC_STOP_TRANSMISSION` plus `xfer_stop`; unsolicited events received before probe completion are queued in `queued_events`; `gb_mmc_switch_voltage()` is a stub returning success, so voltage-switch handling is effectively unimplemented here.

## `sources/bpf-next/drivers/staging/greybus/spi.c`
- Purpose: thin Greybus SPI PHY driver that creates/enables a connection and delegates nearly all SPI controller behavior to `spilib`.
- Key symbols: global `spilib_ops` hook, `gb_spi_probe()`, `gb_spi_remove()`.
- Dependencies/integration: uses `gb_connection_create/enable/disable/destroy`, then calls `gb_spilib_master_init()` / `gb_spilib_master_exit()`; attaches per-device connection state via `gb_gbphy_set_data()`.
- Risks/study notes: `spilib_ops` is file-static and not initialized in this file, so hardware prepare/unprepare behavior depends on some external assignment not shown here; otherwise this file is mostly lifecycle glue.

## `sources/bpf-next/drivers/staging/greybus/spilib.c`
- Purpose: Greybus SPI transport library that exposes a Greybus-backed SPI master/controller to Linux SPI core.
- Key symbols: `struct gb_spilib` tracks controller capabilities and fragmented message state; `gb_spi_operation_create()` packs one or more `spi_transfer`s into a Greybus transfer operation; `gb_spi_transfer_one_message()` loops until a whole `spi_message` is sent/decoded; `gb_spi_get_master_config()` / `gb_spi_setup_device()` discover controller and child-device configuration from the remote side.
- Dependencies/integration: depends on Greybus SPI protocol types and Linux SPI core (`spi_alloc_host`, `spi_register_controller`, `spi_new_device`, `spi_finalize_current_message`); `gb_connection_set_data()` stores the `spi_controller` for later teardown.
- Risks/study notes: fragmentation logic is subtle, especially mixed tx/rx partial transfers and `GB_SPI_XFER_INPROGRESS`; timeout is derived per transfer length/speed; `gb_spi_setup_device()` may instantiate `spidev`, `spi-nor`, or a modalias provided by firmware, so remote configuration directly affects child device creation.

## `sources/bpf-next/drivers/staging/greybus/spilib.h`
- Purpose: minimal public interface for the Greybus SPI helper library.
- Key symbols: `struct spilib_ops` with optional hardware prepare/unprepare callbacks; `gb_spilib_master_init()` / `gb_spilib_master_exit()`.
- Dependencies/integration: intended for Greybus SPI PHY drivers like `spi.c`; only forward-declares `struct device` and `struct gb_connection`.
- Risks/study notes: narrow ABI surface; callers must supply a valid Greybus connection and any optional lifecycle hooks.

## `sources/bpf-next/drivers/staging/greybus/uart.c`
- Purpose: Greybus generic UART driver exposing a `ttyGB*` tty and forwarding data/control/status over Greybus UART operations.
- Key symbols: `struct gb_tty` holds tty port state, FIFO, flow-control credits, runtime-PM state, and serial control lines; request handlers process RX data, serial-state, and receive-credit events; `gb_uart_tx_write_work()` drains the FIFO according to firmware credits; tty ops cover termios, modem control, break, throttling, ioctl wait paths, and close/shutdown.
- Dependencies/integration: depends on Greybus UART protocol, tty core, tty_port lifecycle, IDR minor allocation, kfifo buffering, workqueues, and gbphy runtime PM; probe creates a connection, initializes line coding/control defaults, enables RX, and registers a tty device node.
- Risks/study notes: credit accounting is central and easy to get wrong; `gb_uart_wait_for_all_credits()` imposes a 10s close-time timeout; receive path updates `ctrlin` but visible async icount maintenance is limited in the shown code; disconnect handling relies on `disconnected`, wakeups, and `tty_port_tty_vhangup()` to unwind waiters/users cleanly.

## `sources/bpf-next/drivers/staging/greybus/usb.c`
- Purpose: Greybus USB host-controller stub intended to expose a Greybus-backed USB HCD.
- Key symbols: `struct gb_usb_device`, HCD callbacks `hcd_start`, `hcd_stop`, `hub_control`; `urb_enqueue`, `urb_dequeue`, frame and hub-status helpers are stubbed.
- Dependencies/integration: uses Linux USB HCD framework plus Greybus connection operations; `hub_control()` marshals a Greybus request/response for hub class control messages.
- Risks/study notes: probe hard-disables the driver with `if (1) { ... -EPROTONOSUPPORT; }`, so the transport is intentionally not usable; URB paths are unimplemented (`-ENXIO`), making this file useful mainly as protocol skeleton/reference.

## `sources/bpf-next/drivers/staging/greybus/vibrator.c`
- Purpose: Greybus vibrator protocol driver exposing a sysfs device/class with a writable `timeout` attribute.
- Key symbols: `struct gb_vibrator_device`, `turn_on()`, `turn_off()`, delayed worker `gb_vibrator_worker()`, `DEVICE_ATTR_WO(timeout)`.
- Dependencies/integration: older Greybus bundle driver style, not `gbphy`; uses Greybus connection enable/disable plus bundle runtime PM helpers; creates a `vibrator` class device with a dynamically allocated minor via `ida`.
- Risks/study notes: user API is just timeout-based on/off; delayed work cancellation on re-enable/disconnect is important to avoid duplicated OFF commands; there is no richer input/force-feedback integration visible here.

## `sources/bpf-next/drivers/staging/iio/Kconfig`
- Purpose: top-level staging IIO menu wiring in subdirectories for accel/adc/addac/frequency/impedance-analyzer.
- Key symbols/config: menu `"IIO staging drivers"` guarded by `depends on IIO`; five subordinate `source` entries.
- Dependencies/integration: pure Kconfig aggregation for staging Industrial I/O drivers.
- Risks/study notes: no symbols defined here; enablement is entirely through child Kconfigs.

## `sources/bpf-next/drivers/staging/iio/Makefile`
- Purpose: build aggregation for staging IIO subdirectories.
- Key symbols/config: unconditional `obj-y +=` entries for `accel/`, `adc/`, `addac/`, `frequency/`, `impedance-analyzer/`.
- Dependencies/integration: each subdir internally gates objects by its own `CONFIG_*`.
- Risks/study notes: directory inclusion is unconditional at this level, so symbol gating happens deeper.

## `sources/bpf-next/drivers/staging/iio/accel/Kconfig`
- Purpose: defines the staging accelerometer/inclinometer option for ADIS16203.
- Key symbols/config: `CONFIG_ADIS16203` tristate; depends on `SPI`; selects `IIO_ADIS_LIB` and buffered support conditionally.
- Dependencies/integration: ties this driver into generic ADIS support in the IIO stack.
- Risks/study notes: only one driver is exposed in this submenu.

## `sources/bpf-next/drivers/staging/iio/accel/Makefile`
- Purpose: builds the ADIS16203 driver when enabled.
- Key symbols/config: `obj-$(CONFIG_ADIS16203) += adis16203.o`.
- Dependencies/integration: standard Kbuild glue.
- Risks/study notes: none beyond symbol wiring.

## `sources/bpf-next/drivers/staging/iio/accel/adis16203.c`
- Purpose: IIO SPI driver for the ADIS16203 inclinometer using the shared ADIS library.
- Key symbols: extensive register/bit definitions; `adis16203_read_raw()` and `adis16203_write_raw()` expose raw/scale/offset/calibbias; `adis16203_channels[]` describes supply, aux ADC, X/Y inclination, temperature, timestamp; `adis16203_data` configures generic ADIS startup/self-test/diagnostic behavior.
- Dependencies/integration: depends on `linux/iio/imu/adis.h` helpers such as `adis_init()`, `__adis_initial_startup()`, `devm_adis_setup_buffer_and_trigger()`, and standardized ADIS channel macros.
- Risks/study notes: writable calibration is only mapped for `ADIS16203_SCAN_INCLI_X`; comments flag Y inclination semantics as suspicious (“Fixme”); scaling/offset values are hard-coded from datasheet expectations, so reviewing against hardware docs is important.

## `sources/bpf-next/drivers/staging/iio/adc/Kconfig`
- Purpose: defines staging ADC/temp-sensor support for AD7816/17/18.
- Key symbols/config: `CONFIG_AD7816` tristate; depends on `SPI` and `GPIOLIB || COMPILE_TEST`.
- Dependencies/integration: exposes the driver under the ADC submenu.
- Risks/study notes: single-symbol submenu.

## `sources/bpf-next/drivers/staging/iio/adc/Makefile`
- Purpose: builds the AD7816-family driver.
- Key symbols/config: `obj-$(CONFIG_AD7816) += ad7816.o`.
- Dependencies/integration: standard Kbuild glue.
- Risks/study notes: none.

## `sources/bpf-next/drivers/staging/iio/adc/ad7816.c`
- Purpose: sysfs-centric IIO driver for AD7816/17/18 temperature sensor + ADC devices over SPI with GPIO-assisted protocol sequencing.
- Key symbols: `struct ad7816_chip_info` stores GPIOs, operating mode, selected channel, and OTI threshold cache; `ad7816_spi_read()` / `ad7816_spi_write()` bit-bang control flow around SPI transactions; custom sysfs attrs expose mode, channel, value, and OTI threshold/event configuration; `ad7816_event_handler()` pushes an IIO threshold event on IRQ.
- Dependencies/integration: depends on SPI, gpiod descriptors (`rdwr`, `convert`, optional `busy`), IIO core/sysfs/events, and optional threaded IRQ registration.
- Risks/study notes: user-visible API is largely ad hoc custom sysfs rather than `read_raw`; channel validation is done by comparing `indio_dev->name` strings, which is brittle; busy-waiting on `busy_pin` has no timeout.

## `sources/bpf-next/drivers/staging/iio/addac/Kconfig`
- Purpose: defines the ADT7316/17/18 and ADT7516/17/19 mixed temp/ADC/DAC family plus transport-specific frontends.
- Key symbols/config: core `CONFIG_ADT7316`; optional `CONFIG_ADT7316_SPI` default `y` and `CONFIG_ADT7316_I2C`; bus-specific symbols depend on both bus support and the core symbol.
- Dependencies/integration: separates common logic from SPI/I2C transport wrappers.
- Risks/study notes: transport enablement is modularized cleanly; users can build only the desired bus frontend.

## `sources/bpf-next/drivers/staging/iio/addac/Makefile`
- Purpose: builds the ADT7316 common core and optional bus frontends.
- Key symbols/config: `adt7316.o`, `adt7316-spi.o`, `adt7316-i2c.o` behind their respective `CONFIG_*`.
- Dependencies/integration: `adt7316-spi` / `adt7316-i2c` both depend on exported `adt7316_probe()` and PM ops from the core.
- Risks/study notes: transport modules require the common object to be present.

## `sources/bpf-next/drivers/staging/iio/addac/adt7316-i2c.c`
- Purpose: I2C transport adapter for the ADT7316/751x common driver.
- Key symbols: single-byte and multi-byte SMBus helpers, `adt7316_i2c_probe()` constructing an `adt7316_bus` vtable and forwarding into `adt7316_probe()`.
- Dependencies/integration: depends on `adt7316.h` bus abstraction and `adt7316_pm_ops`; binds multiple compatibles and I2C IDs for both ADT73xx and ADT75xx families.
- Risks/study notes: `multi_read`/`multi_write` loops repeatedly on the same register without incrementing `reg`, which may be intentional for this device’s access pattern or a bug candidate worth checking against the datasheet and common-core expectations.

## `sources/bpf-next/drivers/staging/iio/addac/adt7316-spi.c`
- Purpose: SPI transport adapter for the ADT7316/751x common driver.
- Key symbols: SPI command constants, `adt7316_spi_multi_read()` / `_write()`, three initial dummy writes in probe to switch the part from default I2C mode to SPI mode, then delegation to `adt7316_probe()`.
- Dependencies/integration: uses the shared `adt7316_bus` abstraction and common PM ops; enforces `ADT7316_SPI_MAX_FREQ_HZ`.
- Risks/study notes: the transport-specific SPI mode-switch sequence is critical and hardware-specific; multi-write buffers are stack-allocated to `ADT7316_REG_MAX_ADDR + 2`, so constant correctness matters.

## `sources/bpf-next/drivers/staging/iio/addac/adt7316.c`
- Purpose: large common IIO core for ADT7316/17/18 and ADT7516/17/19 temperature/ADC/DAC devices, mostly via custom sysfs and event attributes.
- Key symbols: `struct adt7316_chip_info` caches config registers, DAC width, interrupt mask, optional LDAC GPIO, and transport ops; many `IIO_DEVICE_ATTR` definitions expose enable/mode/channel/Vref/DAC/temp-offset/bounds/interrupt settings; `adt7316_event_handler()` maps interrupt status bits to IIO events; `adt7316_probe()` identifies family from device name string, sets defaults, optional IRQ, writes initial config, and registers the IIO device.
- Dependencies/integration: depends on the abstract `adt7316_bus`, optional GPIO `"adi,ldac"`, IIO sysfs/events, and exported PM ops `adt7316_pm_ops`; bus wrappers call this shared probe.
- Risks/study notes: interface is heavily sysfs-driven rather than modern channel-based `read_raw`/`write_raw`; many behaviors key off name-string parsing and family bitmasks; interrupt mask logic is nontrivial and partly inverted relative to user-facing semantics; there is explicit code comment calling out “NASTY duplication”.

## `sources/bpf-next/drivers/staging/iio/addac/adt7316.h`
- Purpose: shared header for ADT7316 common core and bus frontends.
- Key symbols: `ADT7316_REG_MAX_ADDR`, `struct adt7316_bus` transport vtable, exported `adt7316_pm_ops`, exported `adt7316_probe()`.
- Dependencies/integration: SPI and I2C wrappers fill this bus abstraction and call the common probe.
- Risks/study notes: common ABI is simple; correctness of multi-read/write semantics is delegated entirely to transport implementations.

## `sources/bpf-next/drivers/staging/iio/frequency/Kconfig`
- Purpose: defines staging DDS driver options for AD9832/35 and AD9833/34/37/38 families.
- Key symbols/config: `CONFIG_AD9832` and `CONFIG_AD9834`, both `tristate` and `depends on SPI`.
- Dependencies/integration: creates the “Direct Digital Synthesis” submenu.
- Risks/study notes: symbol naming is slightly broader than chip coverage (`AD9834` option also covers 9833/37/38).

## `sources/bpf-next/drivers/staging/iio/frequency/Makefile`
- Purpose: builds the staging DDS drivers.
- Key symbols/config: `obj-$(CONFIG_AD9832) += ad9832.o`, `obj-$(CONFIG_AD9834) += ad9834.o`.
- Dependencies/integration: standard Kbuild glue.
- Risks/study notes: none.

## `sources/bpf-next/drivers/staging/iio/frequency/ad9832.c`
- Purpose: IIO/sysfs SPI DDS driver for AD9832/AD9835.
- Key symbols: `struct ad9832_state` caches control words and prebuilt SPI messages/transfers for single-command, frequency, and phase writes; `ad9832_calc_freqreg()`, `ad9832_write_frequency()`, and `ad9832_write_phase()` implement tuning-word encoding; `ad9832_write()` handles all writable sysfs control points.
- Dependencies/integration: depends on clock/regulator frameworks, SPI core, and helper attribute macros from `dds.h`; exposes only sysfs attributes via `iio_info.attrs`.
- Risks/study notes: command packing is protocol-specific and sensitive to address ordering (`addr - i`); there are no readbacks, so driver state is mostly write-only; output-enable semantics map to reset/sleep/clear bits and deserve datasheet cross-checking.

## `sources/bpf-next/drivers/staging/iio/frequency/ad9834.c`
- Purpose: IIO/sysfs SPI DDS driver for AD9833/34/37/38 with waveform and dual-output control differences by chip family.
- Key symbols: `struct ad9834_state`, `ad9834_write_frequency()`, `ad9834_write_phase()`, generic `ad9834_write()`, and `ad9834_store_wavetype()` which enforces family-specific sine/triangle/square constraints.
- Dependencies/integration: uses clock/regulator frameworks, SPI core, and `dds.h` sysfs macros; probe initializes control word defaults and seeds both frequency and phase registers with startup values.
- Risks/study notes: feature matrix is device-ID dependent (`ID_AD9833/37` vs others); some combinations are rejected as reserved modes when `OPBITEN` and `MODE` conflict; startup writes nonzero default frequencies/phases, so probe is not passive.

## `sources/bpf-next/drivers/staging/iio/frequency/dds.h`
- Purpose: macro header for generating repetitive IIO sysfs attribute names for DDS devices.
- Key symbols: `IIO_DEV_ATTR_FREQ`, `IIO_CONST_ATTR_FREQ_SCALE`, `IIO_DEV_ATTR_PHASE`, `IIO_DEV_ATTR_OUT_ENABLE`, `IIO_DEV_ATTR_OUT_WAVETYPE`, and related helpers.
- Dependencies/integration: included by `ad9832.c` and `ad9834.c` to standardize attribute naming under `/sys/bus/iio/devices/...`.
- Risks/study notes: header is naming glue only; no runtime logic.

## `sources/bpf-next/drivers/staging/iio/impedance-analyzer/Kconfig`
- Purpose: defines staging IIO support for AD5933/AD5934 impedance/network analyzer parts.
- Key symbols/config: `CONFIG_AD5933` tristate; depends on `I2C`; selects `IIO_BUFFER` and `IIO_KFIFO_BUF`.
- Dependencies/integration: enables buffered acquisition support by construction.
- Risks/study notes: single-driver submenu.

## `sources/bpf-next/drivers/staging/iio/impedance-analyzer/Makefile`
- Purpose: builds the AD5933 driver when enabled.
- Key symbols/config: `obj-$(CONFIG_AD5933) += ad5933.o`.
- Dependencies/integration: standard Kbuild glue.
- Risks/study notes: none.

## `sources/bpf-next/drivers/staging/iio/impedance-analyzer/ad5933.c`
- Purpose: IIO I2C driver for AD5933/AD5934 impedance analyzer with direct temperature reads and buffered sweep acquisition of real/imaginary data.
- Key symbols: `struct ad5933_state` caches clock, control bytes, range/gain/frequency/sweep state, and delayed-work polling; `ad5933_set_freq()`, `ad5933_setup()`, and `ad5933_calc_out_ranges()` handle configuration; custom sysfs attrs expose excitation range, start/inc frequency, settling cycles, PGA gain, and point count; buffer setup ops plus `ad5933_work()` implement sweep progression and data push.
- Dependencies/integration: depends on I2C SMBus byte access, optional external `mclk`, regulator voltage reading for output-range scaling, and IIO kfifo buffers; delayed work drives a state machine from init excitation through sweep increments.
- Risks/study notes: polling is busy-ish and timer-driven rather than interrupt-based; data acquisition path assumes specific active scan-mask layouts; many attributes bypass standard `read_raw` because the device’s control model does not map neatly to conventional channels.

## `sources/bpf-next/drivers/staging/media/Kconfig`
- Purpose: top-level staging media menu with current and deprecated subtrees.
- Key symbols/config: `STAGING_MEDIA` main gate, `STAGING_MEDIA_DEPRECATED` nested gate, and conditional `source` entries for atomisp/av7110/imx/ipu3/ipu7/max96712/meson/sunxi/tegra and deprecated atmel.
- Dependencies/integration: enabled only when `MEDIA_SUPPORT` is also on.
- Risks/study notes: text explicitly warns these drivers do not meet normal kernel/media API quality.

## `sources/bpf-next/drivers/staging/media/Makefile`
- Purpose: Kbuild aggregation for staging media subdirectories.
- Key symbols/config: per-feature `obj-$(CONFIG_...)` mapping to subdirectories.
- Dependencies/integration: mirrors the Kconfig menu layout, including deprecated Atmel via `CONFIG_VIDEO_ATMEL_ISC_BASE`.
- Risks/study notes: none beyond symbol wiring.

## `sources/bpf-next/drivers/staging/media/atomisp/Kconfig`
- Purpose: config entrypoint for Intel Atom ISP staging support and its sensor subdrivers.
- Key symbols/config: `INTEL_ATOMISP` boolean gate with platform dependencies; `VIDEO_ATOMISP` tristate for the main ISP driver; nested inclusion of `i2c/Kconfig` only when `VIDEO_ATOMISP` is enabled.
- Dependencies/integration: depends on x86/EFI/PCI/ACPI plus several media/platform subsystems (`INTEL_SKL_INT3472`, `IPU_BRIDGE`, `PMIC_OPREGION`, etc.).
- Risks/study notes: sensor subdrivers are intentionally tied to AtomISP and not general-purpose V4L2 sensor drivers.

## `sources/bpf-next/drivers/staging/media/atomisp/Makefile`
- Purpose: very large build recipe for AtomISP core, CSS/ISP support libraries, and sensor i2c subdir.
- Key symbols/config: `obj-$(CONFIG_VIDEO_ATOMISP) += atomisp.o` and `pci/atomisp_gmin_platform.o`; `atomisp-objs +=` hundreds of object files; custom `INCLUDES`, `DEFINES`, and `ccflags-y`.
- Dependencies/integration: stitches together vendor ISP code across many internal subtrees; always enables debug while in staging.
- Risks/study notes: build system complexity is high; duplicated include paths and repeated objects appear in places, so this file is important for understanding legacy integration and compile environment more than behavior.

## `sources/bpf-next/drivers/staging/media/atomisp/i2c/Kconfig`
- Purpose: defines AtomISP-specific sensor-driver options for OV2722 and GC2235.
- Key symbols/config: `VIDEO_ATOMISP_OV2722` and `VIDEO_ATOMISP_GC2235`, both `tristate`, `depends on ACPI`, `I2C`, and `VIDEO_DEV`.
- Dependencies/integration: help text explicitly says these only work with AtomISP.
- Risks/study notes: sensor drivers are not positioned as standalone generic drivers.

## `sources/bpf-next/drivers/staging/media/atomisp/i2c/Makefile`
- Purpose: builds AtomISP sensor modules from the i2c subdir.
- Key symbols/config: `atomisp-gc2235.o` and `atomisp-ov2722.o` behind their respective config symbols.
- Dependencies/integration: standard Kbuild glue for these staging sensors.
- Risks/study notes: none.

## `sources/bpf-next/drivers/staging/media/atomisp/i2c/atomisp-gc2235.c`
- Purpose: AtomISP-specific V4L2 subdevice driver for the GalaxyCore GC2235 2MP raw sensor.
- Key symbols: low-level I2C helpers (`gc2235_read_reg`, `gc2235_write_reg`, `gc2235_write_reg_array`), exposure programming (`__gc2235_set_exposure`), platform-controlled power/clock/GPIO sequencing (`power_ctrl`, `gpio_ctrl`, `power_up`, `power_down`), format/stream/subdev ops, and probe/remove registration.
- Dependencies/integration: tightly coupled to unavailable `gc2235.h`, AtomISP platform glue (`atomisp_gmin_platform.h`, `gmin_camera_platform_data`, `atomisp_register_i2c_module`), V4L2 subdev/media entity/control APIs, ACPI matching, and platform callbacks for regulators, GPIOs, CSI setup, and clocks.
- Risks/study notes: this is not a generic upstream-style sensor driver; it relies on platform callbacks and global state like `is_init`; power sequencing and resolution programming use opaque tables from `gc2235.h`; there are inconsistencies in Bayer format reporting (`SGRBG10` vs `SBGGR10`) visible in different ops that merit attention during review.
