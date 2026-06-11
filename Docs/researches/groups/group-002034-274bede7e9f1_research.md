## `sources/bpf-next/drivers/input/touchscreen/goodix.c`
- Purpose: main Goodix I2C touchscreen driver for older GT9x/GT1x families; handles probe, config loading, IRQ/poll input reporting, pen events, GPIO/reset sequencing, ACPI quirks, and suspend/resume.
- Important symbols: `goodix_ts_data` state is populated here; per-chip behavior comes from `goodix_chip_data` tables (`config_addr`, `config_len`, checksum callbacks). Input path flows through `goodix_ts_read_input_report()`, `goodix_process_events()`, touch/pen reporters, then IRQ or polling handlers.
- Dependencies/integration: uses helpers declared in `goodix.h` and firmware-upload hooks from `goodix_fwupload.c`; depends on regulators, GPIO descriptors, ACPI/OF/DMI matching, Linux input MT APIs, and asynchronous `request_firmware_nowait()` for config blobs.
- Risks/study notes: many hardware-specific branches hinge on `irq_pin_access_method`; async config callback ignores `goodix_configure_dev()` return value; resume may re-send config after version mismatch; DMI quirks alter packet size and axis inversion, so behavior is platform-sensitive.

## `sources/bpf-next/drivers/input/touchscreen/goodix.h`
- Purpose: shared register map, constants, enums, state structs, and cross-file function prototypes for the legacy Goodix driver plus firmware-upload support.
- Important symbols: register definitions for config, request, ID, backup-ref, and boot/upload control; `enum goodix_irq_pin_access_method`; `struct goodix_chip_data`; `struct goodix_ts_data` fields covering regulators, GPIOs, config cache, pen/input state, and firmware-upload buffers.
- Dependencies/integration: included by `goodix.c` and `goodix_fwupload.c`; function declarations define the boundary between main runtime driver and firmware-upload/request handling.
- Risks/study notes: `goodix_ts_data` is a large mutable cross-file state bag; many runtime assumptions are implicit through fields like `firmware_name`, `load_cfg_from_disk`, `bak_ref`, and `config`.

## `sources/bpf-next/drivers/input/touchscreen/goodix_berlin.h`
- Purpose: interface header for the separate “Berlin” Goodix family, whose protocol is explicitly distinct from `goodix.c`.
- Important symbols: revision-specific info addresses (`*_ADDR_A`, `*_ADDR_D`), `struct goodix_berlin_ic_data` transport/revision parameters, exported `goodix_berlin_probe()`, PM ops, and sysfs attribute groups.
- Dependencies/integration: consumed by the Berlin core and the I2C/SPI bus frontends; caller supplies `regmap`, IRQ, input ID, and revision data.
- Risks/study notes: transport-specific read prefix/dummy lengths are part of the ABI between SPI transport and core parser.

## `sources/bpf-next/drivers/input/touchscreen/goodix_berlin_core.c`
- Purpose: core runtime for Goodix Berlin controllers; powers device, validates firmware/IC info, configures MT input, handles IRQ event parsing, and exposes raw register sysfs access.
- Important symbols: checksum validation helpers; packed firmware/IC-info structs; `goodix_berlin_core`; event flow through `goodix_berlin_irq()` and `goodix_berlin_touch_handler()`; `goodix_berlin_parse_ic_info()` extracts only runtime-needed `touch_data_addr`.
- Dependencies/integration: transport-agnostic via `regmap`; used by I2C and SPI wrappers; depends on regulators, optional reset GPIO, MT input subsystem, and exported PM ops plus `registers` binary sysfs attribute group.
- Risks/study notes: comments document the nontrivial partial-read layout for 1/2/>2 contacts; stylus event types are detected but ignored with warnings; raw sysfs register R/W is powerful and minimally filtered; missing features are listed in-file and are real functional gaps.

## `sources/bpf-next/drivers/input/touchscreen/goodix_berlin_i2c.c`
- Purpose: thin I2C transport wrapper for Berlin devices.
- Important symbols: `goodix_berlin_i2c_regmap_conf` uses 32-bit registers and bounded raw transfer sizes; `gt9916_data` selects revision-D address layout; probe delegates to `goodix_berlin_probe()`.
- Dependencies/integration: binds `goodix,gt9916` over I2C, installs shared PM ops and Berlin sysfs groups.
- Risks/study notes: vendor/product IDs in `input_id` are intentionally left unset; only one chip/revision mapping is present here.

## `sources/bpf-next/drivers/input/touchscreen/goodix_berlin_spi.c`
- Purpose: SPI transport wrapper for Berlin devices, with custom read/write framing instead of generic regmap SPI helpers.
- Important symbols: SPI framing constants, `goodix_berlin_spi_read()`/`_write()`, per-revision dummy/prefix lengths, and revision tables for `gt9897` and `gt9916`.
- Dependencies/integration: builds a custom regmap backend on top of `spi_sync()`, then reuses `goodix_berlin_probe()` and shared PM/sysfs.
- Risks/study notes: transport correctness depends on `ic_data->read_dummy_len/read_prefix_len`; buffer allocation is per transfer; `max_raw_read/write` are derived from controller transfer limits and framing overhead.

## `sources/bpf-next/drivers/input/touchscreen/goodix_fwupload.c`
- Purpose: firmware upload and controller-request handling for Goodix parts that boot without persistent firmware/config.
- Important symbols: firmware image layout/checksum logic, upload-mode entry/startup helpers, `goodix_firmware_upload()`, request dispatcher `goodix_handle_fw_request()`, backup-reference preparation, and main-clock response generation.
- Dependencies/integration: called from `goodix.c` during probe, event polling, suspend, and config handling; uses register and state definitions from `goodix.h`.
- Risks/study notes: firmware size/layout is rigid; upload sequence writes large SRAM sections and depends on reset/IRQ-pin control being available; `goodix_save_bak_ref()` assumes backup-ref state is meaningfully initialized, which is worth auditing when no `BAK_REF` request occurred before suspend.

## `sources/bpf-next/drivers/input/touchscreen/gunze.c`
- Purpose: legacy serial (`serio`) driver for Gunze AHL-51S touchscreens.
- Important symbols: fixed 10-byte ASCII packet parser in `gunze_process_packet()`, CR-terminated framing in `gunze_interrupt()`, and simple RS232 input device setup.
- Dependencies/integration: pure serio/input driver with vendor-specific `SERIO_GUNZE` matching; no firmware, PM, or DT/ACPI integration.
- Risks/study notes: parsing uses `simple_strtoul()` over raw packet bytes with minimal validation; bad packets only log warnings and resync on `\r`.

## `sources/bpf-next/drivers/input/touchscreen/hampshire.c`
- Purpose: serial touchscreen driver for Hampshire 4-byte protocol devices.
- Important symbols: bitfield macros reconstruct X/Y/touch from the 4-byte frame; `hampshire_interrupt()` uses start-byte sync and `hampshire_process_data()` emits events.
- Dependencies/integration: serio RS232 binding via `SERIO_HAMPSHIRE`; input device advertises fixed 0..0x1000 axes.
- Risks/study notes: synchronization is weak beyond the high bit on byte 0; unknown bytes are only debug-logged, not aggressively resynchronized.

## `sources/bpf-next/drivers/input/touchscreen/hideep.c`
- Purpose: HiDeep I2C touchscreen driver with normal runtime input handling plus substantial in-field firmware/NVM programming support exposed through sysfs.
- Important symbols: `hideep_ts` aggregates regmap, power, reset, mutex, DWZ metadata, and a shared aligned transfer buffer; programming path includes `hideep_enter_pgm()`, NVM unlock/program/verify helpers, `hideep_load_dwz()`, and `hideep_update_firmware()`; runtime input path is `hideep_irq()` plus `hideep_parse_and_report()`.
- Dependencies/integration: relies on 16-bit little-endian regmap, regulators `vdd`/`vid`, optional reset GPIO, IRQ, sysfs attrs (`version`, `product_id`, `update_fw`), ACPI/OF matching, and a kernel-internal property to force native protocol mode.
- Risks/study notes: firmware update is invasive and hardware-specific, including raw peripheral-register access in program mode; `xfer_buf` is reused across unrelated protocols and depends on alignment comments being true; sysfs-triggered flashing is serialized with `dev_mutex` and IRQ disable, but remains the highest-risk path.

## `sources/bpf-next/drivers/input/touchscreen/himax_hx83112b.c`
- Purpose: Himax I2C driver for `hx83112b` and `hx83100a`, handling reset, product-ID validation, event reads, checksum verification, and MT reporting.
- Important symbols: AHB bus access helpers (`himax_bus_read()`), packed `himax_event` layout, chip-specific `read_events` callbacks, and event pipeline through `himax_handle_input()`.
- Dependencies/integration: uses regmap with 8-bit registers / 32-bit values, reset GPIO, IRQ, touchscreen property parsing, and OF/I2C chip match tables.
- Risks/study notes: checksum failure is nonfatal and just drops the frame; `hx83100a` skips ID checking entirely and only swaps the event-read path; suspend/resume only masks IRQ and does not power-cycle.

## `sources/bpf-next/drivers/input/touchscreen/himax_hx852x.c`
- Purpose: Himax HX852x(ES) driver with regulator-managed power sequencing, runtime open/close hooks, config extraction from SRAM/test mode, and MT/key event decoding.
- Important symbols: variable-size event buffer macros; `hx852x_read_config()` temporarily powers and starts/stops sensing to fetch geometry; `hx852x_handle_events()` decodes coordinates, widths, and optional key bits.
- Dependencies/integration: requires regulators `vcca`/`vccd`, reset GPIO, SMBus byte/word writes plus I2C reads, optional `linux,keycodes`, and PM that coordinates with `input_device_enabled()`.
- Risks/study notes: geometry and `max_fingers` come from controller config, so bad reads affect buffer sizing and slot count; IRQ is `NO_AUTOEN` and tied to input open/close, making userspace device-open semantics important.

## `sources/bpf-next/drivers/input/touchscreen/hp680_ts_input.c`
- Purpose: platform-specific HP Jornada 680 touchscreen driver using SoC ADC and direct register toggling rather than a bus-attached controller.
- Important symbols: delayed-work sampling in `do_softint()`, pen IRQ handler that defers ADC reads, and hard-coded calibration ranges/IO addresses.
- Dependencies/integration: SH/HP6xx platform headers (`asm/adc.h`, `mach/hp6xx.h`), raw MMIO, global input device, and a legacy init/exit module model.
- Risks/study notes: tightly coupled to board registers and timing delays; no device model abstraction, PM, or DT; global state means only one instance.

## `sources/bpf-next/drivers/input/touchscreen/htcpen.c`
- Purpose: ISA touchscreen driver for the HTC Shift embedded controller.
- Important symbols: direct I/O-port reads/writes in `htcpen_interrupt()`, optional module params `invert_x`/`invert_y`, DMI gate to Shift hardware, and ISA probe/remove hooks.
- Dependencies/integration: ISA bus, fixed IRQ 3 and port ranges, DMI matching, input core, and optional PM callbacks.
- Risks/study notes: hardware addresses and IRQ are fixed; driver does raw port IO with minimal abstraction; coordinate validity check is very narrow (`x != X_AXIS_MAX && x != 0`).

## `sources/bpf-next/drivers/input/touchscreen/hycon-hy46xx.c`
- Purpose: HYCON HY46xx I2C touchscreen driver with MT reporting plus a sizable sysfs-backed register-tuning surface.
- Important symbols: checksum-checked 0x44-byte report parser in `hycon_hy46xx_isr()`, `hycon_hy46xx_attribute` metadata/macros for generic sysfs show/store, and parameter/default loading helpers.
- Dependencies/integration: 8-bit regmap, single `vcc` regulator, optional reset GPIO, `linux,keycodes`-free MT input, device properties for threshold/filter/gain defaults, and sysfs groups.
- Risks/study notes: sysfs writes directly modify controller registers with simple range checks only; probe performs a long reset path (`msleep(1000)`) if reset GPIO exists; checksum covers a device-defined length field from the packet.

## `sources/bpf-next/drivers/input/touchscreen/hynitron-cst816x.c`
- Purpose: compact I2C driver for Hynitron CST816x, reporting single-touch coordinates plus optional gesture-to-key events.
- Important symbols: `cst816x_touch` packed payload, `cst816x_gest_idx()` gesture mapping, optional `linux,keycodes` parsing, and IRQ handler that reports ABS_X/ABS_Y and `BTN_TOUCH`.
- Dependencies/integration: optional reset GPIO, I2C register read helper, one OF/I2C compatible (`cst816s`), and classic single-touch input setup.
- Risks/study notes: gesture mapping assumes key array slots for gestures 0x01..0x04 and long-press/default; if `keycodes` are absent or sparse, gesture indexing merits care.

## `sources/bpf-next/drivers/input/touchscreen/hynitron_cstxxx.c`
- Purpose: Hynitron CST3xx driver derived from vendor behavior, with bootloader entry, firmware-info validation, and multitouch reporting over an undocumented protocol.
- Important symbols: chip ops table `hynitron_ts_chip_data`; low-level I2C helpers; firmware-info commands/check codes; touch parser `cst3xx_touch_report()` with custom stop command; input init via `cst3xx_input_dev_int()`.
- Dependencies/integration: reset GPIO is mandatory here; OF provides one chip profile (`cst340` -> `cst3xx_data`); IRQ handler delegates to chip-specific report callback.
- Risks/study notes: comments explicitly admit lack of datasheet and guessed register semantics; touch parsing uses magic bytes and fixed 28-byte buffer sized for 5 contacts; bootloader/probing timing is retry-heavy and hardware-sensitive.

## `sources/bpf-next/drivers/input/touchscreen/ili210x.c`
- Purpose: shared Ilitek ILI210x/211x/212x/251x I2C driver with per-chip touch parsers, IRQ or polling mode, optional calibrate sysfs, and a substantial ILI251x firmware-update implementation.
- Important symbols: `ili2xxx_chip` vtable selects read/parsing/polling behavior; `ili210x_process_events()` loops with software polling after IRQs for chips that need it; ILI251x code handles mode switching, ihex linearization, CRC checks, firmware writes, and sysfs-exposed metadata.
- Dependencies/integration: I2C plus optional reset GPIO; `request_ihex_firmware()` for `ilitek/ili251x.bin`; dynamic sysfs visibility based on chip capabilities; OF/I2C match tables select chip profiles.
- Risks/study notes: firmware update path is complex and intrusive, including bootloader/application mode switches and IRQ masking; `ili251x_read_reg_common()` returns `ret` rather than normalized `error` on failure, which is worth rereading; mixed IRQ/polling semantics are chip-specific.

## `sources/bpf-next/drivers/input/touchscreen/ilitek_ts_i2c.c`
- Purpose: ILITEK driver for 23xx/25xx/Lego-series controllers using a protocol-command table instead of per-register ad hoc logic.
- Important symbols: `ilitek_protocol_map` command table, `ilitek_i2c_write_and_read()`, protocol init/version reads, `ilitek_process_and_report_v6()` multi-packet report parser, and sysfs for firmware version/product ID.
- Dependencies/integration: optional reset GPIO, I2C/ACPI/OF binding, input MT setup based on firmware-reported screen and TP resolution, and PM sleep/wake commands.
- Risks/study notes: parser assumes report ID `0x48` and 64-byte packet chunks; unsupported/old protocol versions are explicitly rejected; suspend may either sleep IC or just rely on wakeup capability policy.

## `sources/bpf-next/drivers/input/touchscreen/imagis.c`
- Purpose: Imagis IST30xx/IST3038x touchscreen driver supporting several protocol variants via a small chip-properties table.
- Important symbols: `imagis_properties` selects register commands, chip ID, protocol-B behavior, and touch-key support; IRQ handler reads interrupt message, then per-finger coordinate words and optional key states.
- Dependencies/integration: regulator bulk supplies `vdd`/`vddio`, DT-only chip matching, input open/close controlling power and IRQ enable, and touchscreen size must come from properties.
- Risks/study notes: driver will fail probe if `touchscreen-size-x/y` are absent; I2C reads are retried but still emit errors per attempt; protocol-B changes coordinate addressing semantics materially.

## `sources/bpf-next/drivers/input/touchscreen/imx6ul_tsc.c`
- Purpose: platform driver for the i.MX6UL on-chip touchscreen controller plus its ADC backend.
- Important symbols: ADC init/calibration in `imx6ul_adc_init()`, hardware workaround `imx6ul_tsc_channel_config()`, TSC setup/start/stop, TSC IRQ measurement path, and ADC completion IRQ for calibration.
- Dependencies/integration: platform resources expose separate TSC/ADC register blocks and IRQs; uses clocks, one `xnur` GPIO, DT properties for timing/averaging/debounce, and input open/close to gate hardware.
- Risks/study notes: driver is heavily timing- and register-sequence-dependent; there is an explicit hardware channel-remap workaround; debounce-delay handling converts time to coarse hardware encodings, so property precision is limited.

## `sources/bpf-next/drivers/input/touchscreen/inexio.c`
- Purpose: legacy serio driver for iNexio serial touchscreens.
- Important symbols: 5-byte frame parser with start-byte sync, macros reconstructing 14-bit X/Y, and standard serio connect/disconnect plumbing.
- Dependencies/integration: RS232 serio protocol `SERIO_INEXIO`; fixed axis range 0..0x3fff; no PM/firmware/configuration interfaces.
- Risks/study notes: unsynchronized bytes are only kernel-debug printed; parser is simple and assumes packet alignment from the top bit of byte 0.
