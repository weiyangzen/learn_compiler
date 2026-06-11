## `sources/bpf-next/drivers/media/tuners/tea5761.c`
- Purpose: Philips TEA5761 FM tuner driver exposing `dvb_tuner_ops` for analog radio tuning over I2C.
- Important symbols: `struct tea5761_priv` stores `tuner_i2c_props`, cached `frequency`, and `standby`; register bit macros document TEA5761 read/write layout; `__set_radio_freq()` builds the 7-byte programming frame; `tea5761_autodetection()` validates manufacturer/chip ID bytes; `tea5761_attach()` allocates state and installs ops.
- Dependencies: Linux I2C core, `media/tuner.h`, `media/dvb_frontend.h`, `tuner-i2c.h` helpers, V4L2 mono/stereo flags.
- Integration role: Meant to be attached by bridge/front-end code that already owns a `dvb_frontend`; status/strength queries are derived from 16-byte device status reads.
- Risks: cached frequency units are inconsistent across paths (`params->frequency` input, `priv->frequency = frq * 125 / 2` output cache); `set_radio_sleep()` reuses cached frequency with `__set_radio_freq()` although the helper expects the raw tuning unit; warning says “should be 5” after a 7-byte transfer; autodetect compares `buffer[15]` to `0x061` but that still numerically equals `0x61`.
- Study notes: frequency math and unit conversion are the main correctness hotspot; `fe->tuner_priv` vs `fe->analog_demod_priv` usage should be checked carefully when tracing callers.

## `sources/bpf-next/drivers/media/tuners/tea5761.h`
- Purpose: public attach/autodetect interface for the TEA5761 tuner.
- Important symbols: `tea5761_autodetection()` and `tea5761_attach()` declarations; Kconfig-gated inline stubs when `CONFIG_MEDIA_TUNER_TEA5761` is unreachable.
- Dependencies: `linux/i2c.h`, `media/dvb_frontend.h`, `CONFIG_MEDIA_TUNER_TEA5761`.
- Integration role: allows bridge drivers to compile against TEA5761 support regardless of config, with stubbed failure behavior when disabled.
- Risks: disabled stubs log at runtime and return `-EINVAL`/`NULL`, so callers must tolerate absent tuner support.
- Study notes: no private state here; this header is only an ABI surface for other media drivers.

## `sources/bpf-next/drivers/media/tuners/tea5767.c`
- Purpose: Philips TEA5767 FM tuner driver implementing analog radio tune/sleep/status/config operations over I2C.
- Important symbols: `struct tea5767_priv` with cached frequency and `tea5767_ctrl`; extensive register bit macros for the 5-byte command/status protocol; `set_radio_freq()` computes divider based on crystal/injection mode; `tea5767_set_config()` copies a caller-supplied `tea5767_ctrl`; `tea5767_autodetection()` heuristically rejects non-TEA5767 devices.
- Dependencies: I2C, V4L2 audio mode constants, `tuner-i2c.h`, `tea5767.h`.
- Integration role: bridge code calls `tea5767_attach()` then may customize behavior through `.set_config`; status and RF strength come from 5-byte reads.
- Risks: attach path does not autodetect before allocation, unlike TEA5761; default config sets `japan_band = 1`, which is surprising and changes band behavior unless overwritten; status helpers read `priv` only for debug/logging but otherwise depend entirely on raw buffer bits.
- Study notes: the core behavior is controlled by `struct tea5767_ctrl`; understanding xtal/injection combinations is necessary before changing frequency formulas.

## `sources/bpf-next/drivers/media/tuners/tea5767.h`
- Purpose: public interface and configuration schema for TEA5767 support.
- Important symbols: `enum tea5767_xtal`; `struct tea5767_ctrl` bitfields for ports, deemphasis, soft mute, band, PLL reference, and LO/xtal mode; attach/autodetect declarations and disabled-driver stubs.
- Dependencies: I2C headers, DVB frontend API, `CONFIG_MEDIA_TUNER_TEA5767`.
- Integration role: callers use `tea5767_ctrl` via `.set_config` to steer tuner behavior without touching driver internals.
- Risks: bitfield layout is C-ABI-sensitive internally, so it is fine in-kernel but should not be treated as a stable external binary layout.
- Study notes: this header is the control contract consumed by `tea5767_set_config()` in the C file.

## `sources/bpf-next/drivers/media/tuners/tua9001.c`
- Purpose: Infineon TUA9001 silicon tuner I2C driver using regmap and frontend callbacks for GPIO-like control lines.
- Important symbols: `tua9001_init()` writes a fixed power-on register script after optional `TUA9001_CMD_RESETN`; `tua9001_set_params()` supports only `SYS_DVBT` and maps bandwidth to register `0x04`, frequency to register `0x1f`; `tua9001_probe()` creates `tua9001_dev`, initializes regmap, and toggles `CEN/RXEN/RESETN`; `tua9001_tuner_ops` exports `.init`, `.sleep`, `.set_params`, `.get_if_frequency`.
- Dependencies: `tua9001_priv.h`, regmap over I2C, frontend callback mechanism, `div_u64`.
- Integration role: registered as a standard `i2c_driver`; platform data must provide the target `dvb_frontend`, and board code must implement callback-controlled pins.
- Risks: only DVB-T is accepted; `client->dev.platform_data` is assumed valid and dereferenced without checking; probe/remove sequencing depends on callback semantics outside this file.
- Study notes: this is a newer regmap-style tuner compared with the older raw-I2C drivers nearby; the callback contract is essential to understand power/reset behavior.

## `sources/bpf-next/drivers/media/tuners/tua9001.h`
- Purpose: public board-integration header for TUA9001.
- Important symbols: `struct tua9001_platform_data` containing `dvb_frontend`; command IDs `TUA9001_CMD_CEN`, `TUA9001_CMD_RESETN`, `TUA9001_CMD_RXEN`.
- Dependencies: DVB frontend headers.
- Integration role: board/platform code passes platform data and implements callback handling for the command IDs.
- Risks: no attach helper here; integration is through I2C device instantiation and platform data, which is older kernel style.
- Study notes: the command constants are the ABI between tuner driver and bridge callback.

## `sources/bpf-next/drivers/media/tuners/tua9001_priv.h`
- Purpose: private definitions shared inside the TUA9001 implementation.
- Important symbols: `struct tua9001_reg_val` for register scripts; `struct tua9001_dev` holding frontend, `i2c_client`, and regmap.
- Dependencies: `tua9001.h`, `linux/math64.h`, `linux/regmap.h`.
- Integration role: keeps driver-private state out of the public header.
- Risks: none beyond ordinary internal struct coupling.
- Study notes: useful for reading `tua9001.c`; no standalone behavior.

## `sources/bpf-next/drivers/media/tuners/tuner-i2c.h`
- Purpose: shared I2C helpers, logging macros, and hybrid-tuner instance management for multiple tuner drivers in this directory.
- Important symbols: `struct tuner_i2c_props`; inline transfer helpers `tuner_i2c_xfer_send/recv/send_recv`; logging macros `tuner_warn/info/err/dbg`; `hybrid_tuner_request_state`, `hybrid_tuner_release_state`, `hybrid_tuner_report_instance_count`.
- Dependencies: Linux I2C core, slab allocation, caller-provided global `LIST_HEAD` for shared-instance drivers.
- Integration role: TEA/XC/simple tuner drivers rely on this header for transport and for deduplicating state when analog/digital sides share the same tuner hardware.
- Risks: logging macros assume a local `priv` symbol; hybrid macros are intrusive and require specific struct members and locking discipline by callers.
- Study notes: this header explains why many attach paths can return an existing shared private object instead of allocating a new one.

## `sources/bpf-next/drivers/media/tuners/tuner-simple.c`
- Purpose: generic driver for older “4 control byte” tuners supporting analog TV, radio, and some digital tuning through static tuner-type tables.
- Important symbols: `struct tuner_simple_priv`; status helpers (`tuner_read_status`, `tuner_signal`, `tuner_stereo`, `tuner_islocked`); config selection path `simple_tuner_params()` -> `simple_config_lookup()` -> `simple_set_tv_freq()` / `simple_set_radio_freq()` / `simple_dvb_configure()`; hybrid instance sharing in `simple_tuner_attach()`.
- Dependencies: `tuner-simple.h`, `tuner-i2c.h`, `media/tuner-types.h`, V4L2 tuner/standard APIs, `tuners[]` database from `tuner-types.c`.
- Integration role: central adapter between `dvb_frontend` ops and the static tuner capability database; supports direct I2C tuning and “calc_regs only” mode when `i2c_adap == NULL`.
- Risks: many hardware-specific branches and magic constants make regression risk high; behavior depends heavily on external `tuners[]` metadata and insmod arrays `atv_input[]`/`dtv_input[]`; some status logic is device-family-specific and not uniform.
- Study notes: start with `simple_tuner_attach()` and the three tuning paths; most complexity is table-driven plus a few special-case chips like TDA9887-assisted tuners and dual-input Philips devices.

## `sources/bpf-next/drivers/media/tuners/tuner-simple.h`
- Purpose: public attach interface for the generic simple tuner driver.
- Important symbols: `simple_tuner_attach()` declaration and disabled-driver inline stub.
- Dependencies: I2C, DVB frontend, `CONFIG_MEDIA_TUNER_SIMPLE`.
- Integration role: bridge drivers use this attach point when a board maps to one of the IDs in `tuners[]`.
- Risks: callers need the correct `type` index from `media/tuner-types.h`; disabled builds fail at runtime with `NULL`.
- Study notes: the real configuration surface is the tuner type ID, not this header itself.

## `sources/bpf-next/drivers/media/tuners/tuner-types.c`
- Purpose: static database mapping tuner type IDs to tuning ranges, control bytes, IF offsets, init/sleep sequences, and capability flags used by `tuner-simple.c`.
- Important symbols: many `struct tuner_range` and `struct tuner_params` arrays; global exported `const struct tunertype tuners[]`; exported `tuner_count`; helper init byte arrays like `tua603x_agc103/112`.
- Dependencies: `media/tuner.h`, `media/tuner-types.h`, kernel module export machinery.
- Integration role: this is the policy/config data source behind `simple_tuner_attach()` and `simple_dvb_configure()`; also documents which tuner IDs are delegated to other dedicated drivers (`TUNER_TEA5767`, `TUNER_TEA5761`, `TUNER_XC4000`, `TUNER_XC5000`, etc.).
- Risks: heavy reliance on magic numbers and duplicated tables; comments admit incomplete normalization and historical FIXME items; incorrect `tunertype` selection upstream will silently misprogram hardware.
- Study notes: treat it as data, not algorithm. For any specific tuner, read its `tuners[]` entry, then the referenced `tuner_params`, then the matching ranges and flags.

## `sources/bpf-next/drivers/media/tuners/xc2028-types.h`
- Purpose: internal bitmask taxonomy for XC2028/XC3028 firmware images and extended V4L2 audio-standard flags.
- Important symbols: firmware-type flags (`BASE`, `DTV6`, `FM`, `SCODE`, `HAS_IF`, etc.), grouping masks (`BASE_TYPES`, `DTV_TYPES`, `STD_SPECIFIC_TYPES`, `SCODE_TYPES`), extra audio/SECAM standard macros beyond stock `videodev2.h`.
- Dependencies: assumes inclusion near V4L2 standard constants.
- Integration role: shared by `xc2028.c` and `xc4000.c` to parse multi-image firmware containers and match requested operating modes.
- Risks: header explicitly says internal-only; the added V4L2-style macros are local extensions, not generic kernel ABI.
- Study notes: these flags are the key to understanding firmware selection logic in `seek_firmware()` and `check_firmware()`.

## `sources/bpf-next/drivers/media/tuners/xc2028.c`
- Purpose: Xceive XC2028/XC3028 tuner driver with asynchronous firmware loading, firmware image selection, SCODE programming, analog/radio/digital tuning, and hybrid instance sharing.
- Important symbols: `struct xc2028_data` for state; firmware metadata structs; `load_all_firmwares()` parses a packed firmware container into per-image blobs; `seek_firmware()` chooses best match by type and `v4l2_std_id`; `load_firmware()` and `load_scode()` stream image chunks over I2C and invoke frontend callbacks for reset/flush; `check_firmware()` is the core state machine; `generic_set_freq()` performs actual tune programming after firmware validation.
- Dependencies: firmware loader API, I2C, tuner helpers, `xc2028.h`, `xc2028-types.h`, DVB/V4L2 APIs, callback commands `XC2028_TUNER_RESET`, `XC2028_RESET_CLK`, `XC2028_I2C_FLUSH`.
- Integration role: attached via `xc2028_attach()`; caller optionally supplies `xc2028_ctrl`; frontend callbacks are mandatory for reset/clock operations used by firmware download.
- Risks: complex firmware/state lifecycle with async `request_firmware_nowait`; many behavior branches depend on firmware version, unreliable readback quirks, and demod-specific SCODE offsets; error handling resets state aggressively and may sleep/retry multiple times.
- Study notes: read in this order: `xc2028_attach()` -> `xc2028_set_config()` -> `load_firmware_cb()`/`load_all_firmwares()` -> `check_firmware()` -> `generic_set_freq()`. Most bugs here will be in firmware matching or power-state transitions, not simple I2C transport.

## `sources/bpf-next/drivers/media/tuners/xc2028.h`
- Purpose: public API/configuration for the XC2028/XC3028 tuner driver.
- Important symbols: default firmware filenames; demod/IF constants like `XC3028_FE_ZARLINK456`; `enum firmware_type`; `struct xc2028_ctrl`; `struct xc2028_config`; callback command IDs.
- Dependencies: DVB frontend API and `CONFIG_MEDIA_TUNER_XC2028`.
- Integration role: caller passes bus/address and optional control policy into `xc2028_attach()`, then firmware loading/tuning behavior follows this config.
- Risks: several fields in `xc2028_ctrl` interact subtly with firmware selection (`scode_table`, `mts`, `demod`, bandwidth toggles, `read_not_reliable`).
- Study notes: this header is the control plane for the complex firmware logic in `xc2028.c`.

## `sources/bpf-next/drivers/media/tuners/xc4000.c`
- Purpose: Xceive XC4000/XC4100 tuner driver with firmware-container parsing, per-standard mode tables, analog/digital tuning, SCODE loading, and shared-instance management.
- Important symbols: `struct xc4000_priv`; `xc4000_standard[]` maps logical TV/radio modes to `audio_mode`, `video_mode`, and IF; firmware parsing in `xc4000_fwupload()` mirrors XC2028-style multi-image containers; `check_firmware()` ensures base/std/SCODE images are loaded; `xc4000_set_params()` configures digital delivery systems; `xc4000_set_analog_params()` maps V4L2 analog standards and audio-policy module parameters into tuner mode indices.
- Dependencies: firmware loader API, `xc4000.h`, `tuner-i2c.h`, `xc2028-types.h` for firmware flag meanings, frontend reset callback `XC4000_TUNER_RESET`.
- Integration role: attached with `xc4000_attach()`, which may detect firmware already resident in shared hardware; once attached it fills `dvb_tuner_ops` for both analog and digital tuning.
- Risks: firmware selection logic is nontrivial and uses “best match” heuristics rather than exact matching only; `ignore_i2c_write_errors` intentionally suppresses some failures due to clock stretching, which can hide marginal bus issues; analog audio selection is driven by module parameter `audio_std`, not per-call input alone.
- Study notes: conceptually similar to XC2028 but with synchronous firmware loading and a different register protocol; compare `xc4000_standard[]`, `check_firmware()`, and the two set-params functions first.

## `sources/bpf-next/drivers/media/tuners/xc4000.h`
- Purpose: public attach/config header for XC4000.
- Important symbols: `struct xc4000_config` with address, default power-management mode, DVB amplitude override, smoothed-CVBS option, and IF frequency; callback command `XC4000_TUNER_RESET`; `xc4000_attach()` declaration/stub.
- Dependencies: firmware headers, `CONFIG_MEDIA_TUNER_XC4000`.
- Integration role: board drivers provide transport address and a few tuner-policy knobs before attaching.
- Risks: config fields influence analog filtering and digital amplitude directly, so bad values can degrade reception without obvious driver errors.
- Study notes: minimal ABI surface; most semantics are implemented in `xc4000_attach()` and tune paths.

## `sources/bpf-next/drivers/media/tuners/xc5000.c`
- Purpose: Xceive XC5000 tuner driver handling firmware upload/init, analog/digital/radio tuning, delayed sleep, chip-variant-specific firmware selection, and shared tuner instances.
- Important symbols: `struct xc5000_priv`; `xc5000_standard[]` lookup table; firmware descriptors `xc5000a_1_6_114` and `xc5000c_41_024_5`; `xc_load_fw_and_init_tuner()` performs request/load/retry/self-calibration/checksum/init-status/PLL validation; tuning helpers split into digital (`xc5000_set_digital_params()`/`xc5000_tune_digital()`), analog TV (`xc5000_config_tv()`/`xc5000_set_tv_freq()`), and radio (`xc5000_config_radio()`/`xc5000_set_radio_freq()`).
- Dependencies: firmware loader, workqueue/delayed work, I2C, `xc5000.h`, tuner helper callbacks for reset.
- Integration role: attached through `xc5000_attach()` with `xc5000_config`; delayed sleep resets hardware after inactivity unless `no_poweroff` is set; resume re-applies previous tuning if initialized.
- Risks: firmware file size is hard-validated against built-in expectations, so mismatched blobs are rejected; many flows depend on reset callback correctness; sleep is deferred asynchronously and can race conceptually with later operations if callers are sloppy, though delayed work is cancelled on retune/init paths.
- Study notes: this driver is more linear than XC2028/XC4000 because firmware is a single expected blob per chip family; `xc_load_fw_and_init_tuner()` is the central function to understand.

## `sources/bpf-next/drivers/media/tuners/xc5000.h`
- Purpose: public attach/config header for XC5000.
- Important symbols: chip IDs `XC5000A`/`XC5000C`; `struct xc5000_config` with address, IF, radio input, xtal, output amplitude, and chip ID; callback ID `XC5000_TUNER_RESET`; radio-input constants; attach declaration/stub.
- Dependencies: firmware headers and `CONFIG_MEDIA_TUNER_XC5000`.
- Integration role: callers describe board wiring and chip variant before `xc5000_attach()`.
- Risks: misdeclared `chip_id`, `xtal_khz`, or `radio_input` will steer firmware and register programming incorrectly.
- Study notes: this header defines the only supported board-level knobs; everything else is runtime state in `xc5000.c`.

## `sources/bpf-next/drivers/media/usb/Kconfig`
- Purpose: top-level Kconfig menu structure for media USB adapter drivers.
- Important symbols/configuration: `MEDIA_USB_SUPPORT` menuconfig; conditional grouping by feature area (`MEDIA_CAMERA_SUPPORT`, `MEDIA_ANALOG_TV_SUPPORT`, `MEDIA_DIGITAL_TV_SUPPORT`, `MEDIA_SDR_SUPPORT`); `source` lines include per-subdirectory Kconfig files such as `airspy`, `em28xx`, `dvb-usb-v2`.
- Dependencies: global Kconfig symbols `USB`, `MEDIA_SUPPORT`, `I2C`, and media capability toggles.
- Integration role: controls which USB media driver subtrees become configurable in kernel builds.
- Risks: visibility of submenus is heavily gated, so driver options may appear “missing” if prerequisite top-level media options are off.
- Study notes: useful for tracing how `CONFIG_USB_AIRSPY` becomes selectable.

## `sources/bpf-next/drivers/media/usb/Makefile`
- Purpose: build-system entrypoint for USB media driver subdirectories.
- Important symbols/configuration: unconditional `obj-y` for DVB USB-only core directories; conditional `obj-$(CONFIG_...)` per driver family, including `airspy/`, `em28xx/`, `au0828/`, etc.
- Dependencies: Kconfig-generated `CONFIG_*` symbols.
- Integration role: maps Kconfig selections to actual directory compilation.
- Risks: some DVB USB directories are always descended into here, so selection logic likely happens deeper in those subtrees.
- Study notes: check this after Kconfig when verifying whether a driver should be built.

## `sources/bpf-next/drivers/media/usb/airspy/Kconfig`
- Purpose: Kconfig entry for the AirSpy USB SDR driver.
- Important symbols/configuration: `config USB_AIRSPY`; `tristate`; depends on `VIDEO_DEV`; selects `VIDEOBUF2_VMALLOC`; module name comment says built module is `airspy`.
- Dependencies: V4L2 core and videobuf2 vmalloc backend.
- Integration role: exposes the build option under the USB SDR section sourced from `drivers/media/usb/Kconfig`.
- Risks: only minimal dependencies are declared here; runtime USB or SDR-specific requirements are not expressed in this snippet.
- Study notes: straightforward single-driver Kconfig stanza.

## `sources/bpf-next/drivers/media/usb/airspy/Makefile`
- Purpose: build rule for the AirSpy driver object.
- Important symbols/configuration: `obj-$(CONFIG_USB_AIRSPY) += airspy.o`.
- Dependencies: `CONFIG_USB_AIRSPY`.
- Integration role: compiles the AirSpy driver source into the kernel or module when enabled.
- Risks: none visible here.
- Study notes: this confirms the module/object name linkage described in the Kconfig help text.
