## `sources/bpf-next/sound/soc/codecs/arizona.c`
- Purpose: shared ASoC support for Wolfson/Cirrus “Arizona” codecs. It centralizes speaker/thermal handling, DAPM event policy, GPIO/mono/common pdata init, DAI clocking and format setup, DVFS, FLL programming, control enums/TLVs, EQ coefficient validation, and DT audio-property parsing.
- Important symbols/config: `arizona_init_*()` helpers wire codec instances to shared behaviors; `arizona_dai_ops`/`arizona_simple_dai_ops` expose startup/format/TDM/sysclk/hw_params hooks; `arizona_dvfs_*()` tracks request bits (`ARIZONA_DVFS_SR1_RQ` etc.); `arizona_set_sysclk()` and `arizona_set_fll*()` implement clock tree/FLL configuration; large exported tables (`arizona_mixer_texts/values`, sample-rate enums, ANC/LHPF/ISRC enums) define user-visible mixer routing and controls.
- Dependencies/integration: tightly coupled to `struct arizona` from MFD core, `regmap`, Linux clocks/regulators/PM runtime, and ASoC DAPM/DAI APIs. Other codec drivers can reuse this file through the exported symbols declared in `arizona.h`.
- Risks: several init helpers ignore `regmap_update_bits()` return values; `arizona_init_spk_irqs()` logs IRQ request failures but always returns `0`; many state machines rely on pending counters/delays (`in_pending`, `out_up_pending`, `out_down_pending`) and async regmap writes, so sequencing bugs would be subtle; `arizona_eq_coeff_put()` rejects unstable filters defensively, but DSP/profile data still needs to match the register layout exactly.
- Study notes: key areas to follow are `arizona_hw_params()` for BCLK/LRCLK/frame calculation, `arizona_set_fmt()` for DAI policy, `arizona_enable_fll()` for live reconfiguration/lock polling, and `arizona_of_get_audio_pdata()` for what DT properties actually influence runtime behavior.

## `sources/bpf-next/sound/soc/codecs/arizona.h`
- Purpose: public shared header for Arizona-class codecs. It defines clock/FLL IDs, mixer-control macros, private driver state structs, exported enums/controls, and prototypes for the shared implementation in `arizona.c`.
- Important symbols/config: `struct arizona_priv` is the main per-codec shared state block (ADSPs, clocks, DAI constraints, DVFS state, jack-detect state); `struct arizona_fll` carries FLL runtime configuration; macros like `ARIZONA_MUX_ENUMS`, `ARIZONA_DSP_WIDGETS`, `ARIZONA_EQ_CONTROL`, and `ARIZONA_LHPF_CONTROL` generate repetitive ASoC widgets/controls.
- Dependencies/integration: includes `linux/mfd/arizona/core.h`, `sound/soc.h`, and `wm_adsp.h`; the inline notifier helpers register against `arizona->notifier`, so consumers can subscribe to shared events without knowing notifier internals.
- Risks: many macros expand into static objects and assume exact register spacing; misuse can silently create mismatched controls/routes. `ARIZONA_MAX_DAI`, `ARIZONA_MAX_ADSP`, and fixed enum sizes are ABI-like limits that dependent codec files must respect.
- Study notes: this header is the map for exported shared functionality. Read it first to understand which parts of `arizona.c` are reusable API versus internal helper.

## `sources/bpf-next/sound/soc/codecs/audio-iio-aux.c`
- Purpose: generic glue driver that exposes IIO channels as simple ALSA SoC auxiliary controls plus a tiny DAPM path per channel.
- Important symbols/config: `struct audio_iio_aux_chan` stores IIO handle, mixer name, min/max raw range, and optional inverted control semantics; `audio_iio_aux_*_volsw()` maps ALSA mixer values to raw IIO reads/writes; `audio_iio_aux_probe()` reads `io-channel-names` and optional `snd-control-invert-range`.
- Dependencies/integration: depends on the IIO consumer API and ASoC component/DAPM APIs. It registers as a platform driver matched by `compatible = "audio-iio-aux"` and creates controls/widgets dynamically during component probe.
- Risks: `widgets[]` and `routes[]` are global static scratch buffers reused for every channel; the comment says ASoC copies them under `client_mutex`, so correctness depends on that internal guarantee. Probe also writes each channel to an initial min/max-derived raw value, which is a visible hardware side effect.
- Study notes: useful as a minimal pattern for “non-codec hardware surfaced as ALSA controls”. The inverted-range handling is the main semantic twist.

## `sources/bpf-next/sound/soc/codecs/aw8738.c`
- Purpose: very small GPIO-driven amplifier driver for AW8738. It models the amp as a DAPM output driver with power sequencing encoded as GPIO pulses.
- Important symbols/config: `struct aw8738_priv` stores the `mode` GPIO and pulse count; `aw8738_drv_event()` toggles the `mode` GPIO `mode` times on power-up, then drives it low on power-down; probe requires DT/property `awinic,mode`.
- Dependencies/integration: platform driver using GPIO descriptors plus ASoC DAPM widgets/routes only; there is no regmap/I2C layer here.
- Risks: mode selection is encoded purely by pulse count and fixed delays (`udelay(2)`, `msleep(40)`), so timing sensitivity is high. Probe returns `-EINVAL` if the property is absent, with no default/fallback mode.
- Study notes: the entire integration surface is the DAPM event callback. If behavior is wrong, inspect GPIO waveform timing before anything in ASoC.

## `sources/bpf-next/sound/soc/codecs/aw87390.c`
- Purpose: Awinic AW87390/AW87391 smart-amp codec driver. It supports profile-based register programming from firmware and a special hardcoded init path for the Anbernic RG-DS board variant.
- Important symbols/config: `aw87390_request_firmware_file()` loads `aw87390_acf.bin` and hands it to AW88395 parser helpers; `aw87390_profile_*()` exposes profile selection as an ALSA enum; `aw87390_drv_event()` powers the PA on/off via DAPM; `aw87391_rgds_codec_init()` hardcodes undocumented register writes for the RGDS AW87391 path.
- Dependencies/integration: depends on regmap/I2C, ASoC, Linux firmware loader, and external AW88395 profile/container helpers (`aw88395_dev_load_acf_check`, `aw88395_dev_cfg_load`). Matching is via I2C IDs and OF compatibles, with `of_match.data` selecting the RGDS component variant.
- Risks: profile changes while powered cause full off/on cycling. The RGDS path programs many undocumented registers with no validation and minimal error handling. `aw87390_power_on()` writes `AW87390_POWER_DOWN_VALUE` before applying the profile, so the real power-up contract is external to this file’s naming.
- Study notes: separate the generic AW87390 firmware/profile flow from the AW87391 RGDS board-specific path; they share the same top-level driver but behave quite differently.

## `sources/bpf-next/sound/soc/codecs/aw87390.h`
- Purpose: register/mask/constant header for AW87390 and AW87391 plus the small private wrapper struct used by `aw87390.c`.
- Important symbols/config: register addresses, chip IDs, firmware filename (`AW87390_ACF_FILE`), power/profile state enums, AW87391 bitfield helpers, and `AW87390_PROFILE_EXT` for building profile controls. `struct aw87390` ties together `aw_device`, mutex, regmap, firmware container, and optional regulator.
- Dependencies/integration: the header assumes an external `struct aw_device`/`struct aw_container` from the AW88395 support code. Driver logic uses these constants directly for regmap programming and control creation.
- Risks: the header mixes AW87390 and AW87391 register definitions in one namespace, so caller confusion is easy. Many board-specific magic values in the `.c` file are not abstracted here, limiting readability.
- Study notes: treat this mostly as the register contract for the `.c` file; the real profile/container semantics live outside this header.

## `sources/bpf-next/sound/soc/codecs/aw88081.c`
- Purpose: smart-amp codec driver for AW88081 and AW88083 with firmware-loaded profiles, playback/capture DAI, delayed/asynchronous PA startup, fade controls, and variant-specific start/stop sequences.
- Important symbols/config: `struct aw88081` tracks `aw_device`, work item, firmware container, `devtype`, and `phase_sync`; `aw88081_dev_start()`/`aw88083_dev_start()` encode variant-specific power sequences; `aw88081_request_firmware_file()` loads `aw88081_acf.bin`; ALSA controls expose volume, fade step/times, and profile selection.
- Dependencies/integration: uses regmap/I2C, firmware loading, delayed work, ASoC DAI/component/DAPM APIs, and AW88395 config/profile parsers. I2C ID driver data selects `AW88081` vs `AW88083`, which also chooses a different regmap max-register config.
- Risks: startup is retry-based and may run asynchronously from DAPM (`queue_delayed_work()`), so race potential exists around profile/volume updates despite the main mutex. `aw88081_volume_set()` enables AW88083 I2C write mode but only disables it on the “unchanged” path, which looks like a write-enable leak for AW88083. Power-state transitions rely heavily on undocumented chip behavior and fixed sleeps.
- Study notes: the most important split is variant handling: AW88081 validates PLL/sys status and TX feedback, while AW88083 uses a lighter path with explicit `I2C_WEN` toggling.

## `sources/bpf-next/sound/soc/codecs/aw88081.h`
- Purpose: register definitions, bit masks, timing constants, firmware name, DAI capabilities, and small enums for AW88081/AW88083.
- Important symbols/config: exhaustive register map, status-bit composites (`AW88081_BIT_PLL_CHECK`, `AW88081_SWS_SYSST_CHECK`), power/mute/I2S TX masks, device IDs/names, audio rates/formats, and constants controlling retries and fade timing.
- Dependencies/integration: this header is consumed directly by `aw88081.c`; several masks use inverted-mask style expected by `regmap_update_bits()`.
- Risks: mask macros are dense and easy to misuse because many are “clear masks” rather than field masks. AW88081 and AW88083 fields share one header, so code must pick the right family carefully.
- Study notes: read this alongside the start/stop code; many runtime checks are just comparisons against the composite constants defined here.

## `sources/bpf-next/sound/soc/codecs/aw88166.c`
- Purpose: more complex smart-amp driver for AW88166 with DSP firmware/config loading, SRAM/CRC validation, efuse-derived calibration (`icalk`/`vcalk`/`vcalb`), runtime calibration resistance update, optional reset GPIO, and profile-based startup.
- Important symbols/config: `struct aw88166` caches calibration/CRC/reinit state and delayed startup context; `aw88166_dev_fw_update()` programs register, DSP FW, and DSP CFG sections; `aw_dev_hw_crc_check()` validates both FW and CFG in device RAM; `aw88166_dev_start()` performs PLL/sys checks, CRC, DSP enable, calibration restore, and mute/feedback sequencing.
- Dependencies/integration: depends on regmap/I2C, firmware loader, GPIO reset, delayed work, ASoC DAI/component/DAPM, and external AW88395 parsing plus external DSP helpers (`aw_dev_dsp_read/write`) exposed through `aw_device`.
- Risks: this file has the heaviest statefulness. Recovery/backup helpers manipulate retained calibration/config state and a bad ordering could corrupt DSP runtime. `aw_dev_backup_sec_record()` calls `aw_dev_init_re_update(..., AW88166_RECOVERY_SEC_DATA)`, which looks suspicious given the function name. Multiple paths ignore some intermediate errors or keep going after debug-only failures.
- Study notes: study the update/start pipeline in order: register container load, DSP memory clock switch, SRAM self-check, DSP FW/CFG writes, backup/restore of calibration fields, then startup-time CRC and DSP watchdog validation.

## `sources/bpf-next/sound/soc/codecs/aw88166.h`
- Purpose: register/mask/constant header for AW88166, including DSP address map, CRC control fields, efuse extraction fields, calibration math constants, and driver policy enums.
- Important symbols/config: defines DSP RAM addresses (`AW88166_DSP_CFG_ADDR`, `AW88166_DSP_FW_ADDR`), CRC and memory-clock controls, PLL/sys/int composite check masks, efuse bit extraction masks for `icalk`/`vcalk`, calibration conversion macros, and enums for DSP mode, memclk source, startup mode, and force-update flags.
- Dependencies/integration: intended for direct use by `aw88166.c`; many constants encode device-specific DSP ABI assumptions such as RAM addresses, CRC base addresses, and scaling formulas.
- Risks: this header contains many implicit contracts with device firmware/DSP memory layout. Changing any of the address/scaling constants would affect firmware compatibility, not just driver behavior.
- Study notes: the DSP-related constants are the key differentiator from simpler Awinic drivers. This header is effectively part register map, part DSP protocol description.

## `sources/bpf-next/sound/soc/codecs/aw88261.c`
- Purpose: smart-amp codec driver for AW88261 with firmware-loaded profiles, fade controls, DAPM-driven power sequencing, efuse-based calibration, optional force-register tuning, and explicit DVDD regulator enable at probe.
- Important symbols/config: `aw88261_dev_fw_update()` applies the selected profile’s register section; `aw88261_dev_start()` handles PLL/sys checks, TX feedback enable, optional forced boost tuning, mute release, and power-state tracking; `aw88261_request_firmware_file()` loads configurable firmware (`firmware-name` property or `AW88261_ACF_FILE`); ALSA controls expose playback volume, fade parameters, and profile selection.
- Dependencies/integration: uses I2C/regmap, firmware loader, ASoC, delayed work, regulator API (`devm_regulator_get_enable("dvdd")`), and AW88395 profile/container helpers. DAPM widgets/routes/controls are added manually in component probe instead of via static component-driver tables.
- Risks: startup is asynchronous unless sync mode is requested, so profile/volume changes can interleave with queued work. `aw88261_dev_reg_update()` preserves some live hardware bits from `SYSCTRL`, meaning profile application is not a pure overwrite. Calibration (`aw88261_dev_set_vcalb()`) depends on efuse reads and division by `vcalk`; it explicitly errors on zero.
- Study notes: the interesting device-specific parts are `aw88261_frcset_check()` and `aw88261_reg_force_set()`, which gate extra boost/force-PWM tuning from efuse-derived configuration, plus the careful preservation of mute/power bits during profile register updates.
