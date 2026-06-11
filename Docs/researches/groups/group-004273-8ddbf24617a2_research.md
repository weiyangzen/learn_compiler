## `sources/bpf-next/sound/soc/codecs/aw88261.h`
- Register/bitfield header for the AW88261 smart amplifier codec: it defines the full 8-bit register map, SYSST/SYSINT health masks, power/mute/volume/I2S/PLL fields, efuse calibration constants, firmware filename, supported PCM rates/formats, and the per-device wrapper `struct aw88261`.
- Integration is via ALSA SoC, `regmap`, GPIO reset, delayed work, and an external `struct aw_device`; study `REG_VAL_TO_DB`/`DB_TO_REG_VAL`, `AW88261_PROFILE_EXT`, and startup status masks first. Visible risk: `AW88261_AMPPD_*` macros are defined twice, which is probably intended-identical redefinition but is easy to misread during maintenance.

## `sources/bpf-next/sound/soc/codecs/aw88395/aw88395.c`
- Top-level ASoC codec driver for AW88395: sets up regmap endianness, I2C probe, firmware loading, ALSA DAI/capture/playback capabilities, DAPM widgets/routes, delayed asynchronous start, and mixer controls for volume, fade timing, calibration resistance, and profile selection.
- It delegates almost all hardware logic to `aw88395_device.c` and ACF parsing to `aw88395_lib.c`; the main integration points are `aw88395_start()`, `aw88395_request_firmware_file()`, DAPM playback power events, and `devm_snd_soc_register_component()`. Study note: profile changes stop/restart the PA under `aw88395->lock`, so this file is mostly lifecycle/orchestration rather than register programming.

## `sources/bpf-next/sound/soc/codecs/aw88395/aw88395.h`
- Small public header for the codec wrapper: names the chip/I2C device, start timing/retry limits, PCM capabilities, mixer macro `AW88395_PROFILE_EXT`, stream-start mode enums, and `struct aw88395` holding the shared `aw_device`, lock, reset GPIO, delayed work, regmap, and loaded ACF blob.
- Its role is glue between the ALSA-facing codec driver and the lower-level device/parser layers. Study note: almost all chip-specific register and DSP details live elsewhere (`aw88395_reg.h`, `aw88395_device.h`), so this file is the ownership/lifetime boundary rather than a configuration source.

## `sources/bpf-next/sound/soc/codecs/aw88395/aw88395_data_type.h`
- Schema header for the ACF/profile binary format: defines header versions, device/default-entry types, section kinds, profile kinds/status, and the in-memory structures used while parsing firmware/config blobs (`aw_cfg_hdr`, `aw_cfg_dde{,_v1}`, `aw_prof_desc`, `aw_prof_info`).
- Integration role is binary ABI description shared by the parser and device-loader paths; `ACF_FILE_ID`, `hdr_version`, `data_type`, `data_offset`, and per-profile `sec_desc[]` are the key fields to follow. Risk/study note: these layouts are effectively wire-format contracts, so field widths/order matter more than normal C struct convenience.

## `sources/bpf-next/sound/soc/codecs/aw88395/aw88395_device.c`
- Core AW88395 hardware library: implements DSP register read/write, profile firmware/config application, CRC validation, PLL/SYSST/SYSINT checks, fade/mute/power sequencing, calibration (`RA`, `RE`, `VCALB`), SRAM tests, start/stop flows, DT channel parsing, and profile getters/setters on the shared `struct aw_device`.
- Major dependencies are `regmap`, `i2c`, Linux CRC32, `aw88395_reg.h` bitfields, and profile data populated by `aw88395_lib.c`; the critical execution path is `aw88395_dev_init()` -> `aw88395_dev_fw_update()` -> `aw88395_dev_start()`/`aw88395_dev_stop()`. Visible risks: `aw_dev_dsp_update_fw()` and `aw_dev_dsp_update_cfg()` ignore the return value from `aw_dev_dsp_update_container()`, so DSP write failures can be dropped; `aw_dev_dsp_set_crc32()` uses an unusual `crc_data_len & 0x11` validity check that deserves scrutiny.

## `sources/bpf-next/sound/soc/codecs/aw88395/aw88395_device.h`
- Internal device API/state header: defines runtime enums for power/fw/memclk/DSP modes, DSP data widths, calibration bounds and conversion helpers, firmware filename, and the central `struct aw_device` with profile metadata, regmap/i2c handles, fade settings, CRC scratch buffer, calibration state, and volume/VMAX descriptors.
- This is the ABI between the AW88395 codec driver, the parser, and other reusers such as AW88399. Study note: `struct aw_device` is deliberately generic enough to carry parsed profile blobs plus mutable runtime state, so understanding its fields makes the `.c` files much easier to follow.

## `sources/bpf-next/sound/soc/codecs/aw88395/aw88395_lib.c`
- ACF parsing/checking library: validates file/header CRC8, parses nested “multi-bin” containers, extracts register/DSP FW/DSP CFG sections, supports two header generations, selects device-specific or default entries, and builds the final `aw_prof_info` table exposed to the runtime.
- It depends on the schema in `aw88395_data_type.h`, legacy bin header constants from `aw88395_lib.h`, and `aw_device` state for bus/address/channel filtering. High-value study points are `aw_parsing_bin_file()`, `aw_dev_parse_data_by_sec_type{,_v1}()`, and the `*_valid_prof()` compaction logic; visible risk: `aw_dev_create_prof_name_list_v1()` allocates `prof_name_list` as `count * PROFILE_STR_MAX` bytes even though the field type is `char **`, which looks like a real size/type mismatch.

## `sources/bpf-next/sound/soc/codecs/aw88395/aw88395_lib.h`
- Constant/structure header for parsing the older embedded bin format inside ACF sections: header offsets, lengths, bin type/version enums, `bin_header_info`, and the flexible `aw_bin` container used by the parser.
- Integration role is parser-internal ABI rather than runtime control; the important symbols are the offset macros (`BIN_DATA_TYPE_OFFSET`, `VALID_DATA_ADDR_OFFSET`, etc.) because the parser does a lot of pointer arithmetic with them. Study note: many parsing bugs here would be silent offset mistakes rather than obvious type errors.

## `sources/bpf-next/sound/soc/codecs/aw88395/aw88395_reg.h`
- AW88395 register/DSP programming header: declares the register map, chip ID, status/mask macros, power/mute/I2S/PLL/memclk fields, efuse sign-extension helpers, DSP RAM addresses, calibration math constants, CRC location, and DSP parameter addresses such as `AW88395_DSP_REG_CFG_ADPZ_RE`.
- This file is the hardware contract consumed heavily by `aw88395_device.c`; `AW88395_BIT_PLL_CHECK`, `AW88395_BIT_SYSST_CHECK`, `AW88395_DSP_CFG_ADDR`, `AW88395_DSP_FW_ADDR`, and volume conversion fields are the most important symbols to map first. Risk/study note: the driver relies on inverted-mask style macros (`~FIELD_MASK` passed to `regmap_update_bits`), so reading call sites requires keeping that convention straight.

## `sources/bpf-next/sound/soc/codecs/aw88399.c`
- Full ASoC driver plus substantial device logic for AW88399: I2C/regmap probe, ALSA controls/DAPM, firmware loading through the shared AW88395 parser, PA start/stop sequencing, DSP FW/CFG download, hardware CRC checks, dither handling, efuse-based VCALB calculation, and an exposed speaker calibration flow triggered by mixer controls.
- It reuses `struct aw_device` and the ACF loader from the AW88395 stack but implements AW88399-specific register semantics locally. Key study points are `aw88399_dev_fw_update()`, `aw88399_dev_start()`, calibration helpers (`aw_cali_svc_*`), and the register preprocessing in `aw_dev_update_reg_container()`; visible risks include inconsistent TX-disable register targeting in `aw_dev_i2s_tx_enable()` (enable uses `I2SCTRL3`, disable uses `I2SCFG1`) and `aw_dev_check_mode2_pll()` not storing the return value of the mode1 restore `regmap_update_bits()`.

## `sources/bpf-next/sound/soc/codecs/aw88399.h`
- Combined register/config header for AW88399: exposes the full register map, DSP SRAM/ROM addresses, CRC control fields, calibration constants, PCM capabilities, profile-control macro, mode enums, timing constants, and wrapper `struct aw88399` that adds check-mode, CRC, VCALB, and dither state on top of `struct aw_device`.
- Integration role is similar to `aw88261.h`: it is both hardware contract and codec-driver configuration surface. Study note: compared with AW88395, this part adds hardware CRC machinery and explicit calibration service support, so the CRC/DSP address constants are the first places to compare when reading cross-chip reuse.

## `sources/bpf-next/sound/soc/codecs/bd28623.c`
- Simple platform ASoC codec driver for a ROHM class-D speaker amp with no register bus: powers regulators, toggles reset/mute GPIOs, exposes one boolean “Speaker Switch” control, and registers a stereo playback-only DAI plus basic DAPM endpoints.
- Dependencies are regulator bulk APIs, optional GPIO descriptors, and standard component suspend/resume hooks; integration is entirely board-level through DT/platform data rather than firmware parsing. Visible risks: `reset_gpio` and `mute_gpio` are requested with `devm_gpiod_get_optional()` but later used unconditionally, and `bd28623_set_switch_spk()` returns `0` even when the control value changes, which is atypical for ALSA kcontrol setters.

## `sources/bpf-next/sound/soc/codecs/bt-sco.c`
- Minimal generic Bluetooth SCO codec component: defines DAPM endpoints for SCO RX/TX and two DAIs, one narrowband (`8 kHz`) and one wideband-capable (`8/16 kHz`), both mono S16_LE for playback/capture.
- Integration role is as a virtual codec endpoint for machine drivers rather than hardware control. Study note: the file is intentionally tiny; the main things to remember are the platform IDs/OF compatibles and that routing maps physical `RX` into capture and playback into physical `TX`.

## `sources/bpf-next/sound/soc/codecs/chv3-codec.c`
- Barebones platform codec for Google Chameleon v3: registers one capture-only DAI named `chv3-codec-hifi` with fixed 8-channel, continuous-rate, 32-bit LE capability and otherwise no controls or DAPM.
- Its role is effectively a capability stub for a larger system integration. Study note: there is no runtime logic here, so all behavior is in the machine/CPU-side linkage.

## `sources/bpf-next/sound/soc/codecs/cirrus_legacy.h`
- Tiny helper header for older Cirrus parts: `cirrus_read_device_id()` bulk-reads three bytes from regmap and packs them into a 20-bit-style device ID layout.
- Integration is purely utility-level; it depends on `regmap_bulk_read()` and `ARRAY_SIZE`. Study note: the bit packing is the only real logic, so this file matters mainly when matching older Cirrus chip ID formats.
