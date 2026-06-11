## `sources/bpf-next/sound/soc/codecs/tas2781-i2c.c`
- Purpose: multi-chip ASoC codec driver for a broad TI smart-amp family over I2C, centered on TAS2563/TAS2781 but sharing control, firmware, calibration, and DAI plumbing across TAS20xx/TAS25xx/TAS58xx variants.
- Important symbols/configuration: `tasdevice_id[]`, `tasdevice_of_match[]`, `tasdevice_acpi_match[]` define chip binding; `tas2563_cali_start_reg[]` and `tas2781_cali_start_reg[]` are hard-coded calibration entry/restore templates; `tasdevice_dai_driver[]` exposes one playback/capture DAI; `tasdevice_cali_controls[]`, per-chip `*_snd_controls[]`, and dynamic `tasdevice_*_create_*ctrls()` build ALSA mixer/bytes controls.
- Dependencies: heavily delegates to shared TAS support layers via `tasdevice_*` helpers, firmware parsers (`tasdevice_rca_parser`, `tasdevice_dsp_parser`), calibration loader (`tas2781_load_calibration`), and TLV tables from `sound/tas*tlv.h`; relies on regmap, firmware API, ASoC core, DT/ACPI property APIs, and optional debugfs.
- Integration role: probe path parses addressing/IRQ/reset GPIO, initializes shared state, registers the ASoC component, then async firmware load creates RCA/profile controls first and optionally DSP/calibration controls depending on chip family. Runtime hooks mainly expose vendor-specific mixer bytes interfaces for calibration data exchange and profile/program/config selection.
- Risks: calibration/control packet formats are ad hoc and index-heavy (`src[17 + j * 21]`, `14 + priv->ndev * 9`, etc.), so format drift is easy to break silently; many helpers ignore or compress device-level write failures into logs; firmware load is intentionally non-fatal for several paths, so partial feature availability is normal and must be accounted for in userspace.
- Study notes: the file’s real logic split is 1) generic ALSA control wrappers, 2) TAS2563/TAS2781 calibration state backup/restore, 3) async firmware/DSP/calibration lifecycle, 4) ASoC/DAI registration, 5) bus binding. Read alongside the shared `tasdevice_*` library to understand actual register I/O and firmware semantics.

## `sources/bpf-next/sound/soc/codecs/tas2783-sdw.c`
- Purpose: SoundWire/SDCA ASoC driver for a single TAS2783 smart amplifier, including firmware download, calibration retrieval from EFI, SDCA regmap configuration, runtime PM, and stream/power sequencing.
- Important symbols/configuration: `tas2783_prv` is the device state; `tas2783_reg_default[]` and `tas2783_init_seq[]` seed post-download register state; `tas_fw_hdr`/`tas_fw_file` describe the proprietary firmware container; `tas2783_sdca_mbq_size()` defines SDCA multi-byte register widths and effectively the register ABI; `tas_sdw_ops` wires attach/status and port prep behavior.
- Dependencies: Linux SoundWire/SDCA stack (`sdw_*`, `sdca_*`, `sdca_regmap_*`), regmap MBQ backend, ASoC DAI/component APIs, firmware loader, EFI variable API, CRC32, PCI ancestry for firmware naming, and optional utility hooks from `tas25xx_register_misc()`.
- Integration role: on SoundWire attach, the driver builds an SDCA-aware regmap, registers an ASoC component/DAI, resets the part, asynchronously downloads a firmware blob named from PCI subsystem or `link_id`/`unique_id`, optionally applies EFI-backed calibration, then enables playback/capture streams through SoundWire stream configuration and explicit PDE power-state changes.
- Risks: firmware parsing trusts packed binary layout and only does limited structural validation; `tas2783_validate_calibdata()` casts raw bytes to `u32 *`, which is format-sensitive and assumes native endianness/layout; playback hard-fails before firmware download completes; attach/resume ordering is delicate because regcache sync, firmware wait, and SoundWire reattach state all interact.
- Study notes: the most important path is `tas_update_status()` -> `tas_io_init()` -> `tas2783_fw_ready()`. For stream debugging, follow `tas_sdw_hw_params()` and `tas_port_prep()`. For persistent tuning, study the EFI calibration format: magic `2783`, speaker count, timestamp, parameter blocks, trailing CRC32.

## `sources/bpf-next/sound/soc/codecs/tas2783.h`
- Purpose: local register/addressing/constants header for TAS2783 SoundWire support.
- Important symbols/configuration: `TASDEV_REG_SDW(book, page, reg)` encodes the chip’s book/page/register addressing into a 32-bit regmap address; `TAS2783_*` register macros define volume, reset, memory ranges, and calibration registers; `TAS2783_SDCA_ENT_*` and `TAS2783_SDCA_CTL_*` map SDCA entities/controls used throughout the driver.
- Dependencies: assumes ALSA PCM format/rate macros and SoundWire/SDCA control macros are in scope where included; optional misc utility functions are compiled behind `CONFIG_SND_SOC_TAS2783_UTIL`.
- Integration role: this header is the contract between `tas2783-sdw.c` and the hardware register/SDCA namespace. It also defines calibration payload sizing limits (`TAS2783_CALIB_*`) used for EFI data validation.
- Risks: `TASDEV_REG_SDW()` is foundational; any misunderstanding of book/page encoding breaks all regmap accesses. Calibration size macros encode the wire/storage format, so changing them has compatibility impact with stored EFI blobs.
- Study notes: read this first before the `.c` file; it explains the address space model and the SDCA entity numbering that otherwise looks opaque in the big default tables.

## `sources/bpf-next/sound/soc/codecs/tas5086.c`
- Purpose: ASoC codec driver for TAS5086, a six-channel PWM amplifier with unusual mixed-width registers and muxable input/output routing.
- Important symbols/configuration: custom `tas5086_reg_write()`/`tas5086_reg_read()` implement 1-byte and 4-byte register accesses because generic regmap bus ops are insufficient; `tas5086_hw_params()` derives clock-rate, MCLK/Fs ratio, SCLK ratio, serial format, and sample width into the device’s compact register encoding; DAPM mux widgets expose per-channel input selection and PWM output routing.
- Dependencies: regmap with custom bus callbacks, regulator bulk control, optional reset GPIO, ASoC component/DAI/DAPM APIs, DT properties `ti,charge-period` and `ti,mid-z-channel-N`.
- Integration role: the driver powers the codec, validates the device ID, registers a playback-only DAI, and exposes classic mixer controls plus deep DAPM mux topology for channel-to-input and PWM-to-channel mapping.
- Risks: comments explicitly note regmap is only safe because the driver avoids higher mixed-width registers beyond the handled set; the DAPM route table is repetitive and includes duplicate Channel 2 input routes, so topology maintenance is error-prone; `tas5086_sample_rates[]` includes `38000`, which looks suspicious relative to advertised PCM rates and merits verification.
- Study notes: the interesting parts are the custom register I/O and the format packing in `tas5086_hw_params()`. The device is clock-slave only, and de-emphasis behavior depends on the current sample rate cached in software.

## `sources/bpf-next/sound/soc/codecs/tas571x.c`
- Purpose: shared ASoC I2C driver family for multiple TAS571x/TAS57xx amplifiers with per-chip supplies, register defaults, controls, and coefficient layouts.
- Important symbols/configuration: `struct tas571x_chip` parameterizes each variant; `tas571x_private` carries runtime state; `tas571x_reg_{read,write}` and `tas571x_reg_{read,write}_multiword()` handle the family’s variable-width registers; `BIQUAD_COEFS` and `tas571x_coefficient_*` expose 20-byte biquad coefficients as integer ALSA controls; variant tables (`tas5707_chip`, `tas5717_chip`, `tas5721_chip`, `tas5733_chip`, `tas5753_chip`) bind controls/regmaps/supply sets.
- Dependencies: common register definitions from `tas571x.h`, regmap with custom bus callbacks, optional `mclk`, regulators, reset/pdn GPIOs, ASoC DAI/component APIs.
- Integration role: one generic probe selects chip data from match tables, powers the part, initializes regmap, toggles reset, patches component controls dynamically from the chosen chip profile, and registers a single stereo playback DAI.
- Risks: coefficient controls allow raw 32-bit userspace writes directly into DSP coefficient registers with no semantic validation; several devices rely on register-width quirks (`vol_reg_size` 1 vs 2), so reuse across variants is easy to get wrong; GPIO/reset/power sequencing is minimal and may be board-sensitive.
- Study notes: this file is mostly a chip-family framework plus large static data. Track behavior through three layers: generic I/O/helpers, per-chip metadata, then standard ASoC callbacks (`set_fmt`, `hw_params`, `mute`, bias transitions).

## `sources/bpf-next/sound/soc/codecs/tas571x.h`
- Purpose: register map and coefficient register definitions for the TAS571x/TAS57xx family driver.
- Important symbols/configuration: core control registers (`TAS571X_*_REG`), soft-mute and shutdown bitfields, and large blocks of 20-byte biquad register addresses for TAS5707, TAS5717, and TAS5733.
- Dependencies: consumed directly by `tas571x.c`; no standalone behavior.
- Integration role: provides the per-variant symbolic register addresses that back both regmap defaults and userspace-exposed coefficient controls.
- Risks: because coefficient register ranges are exposed directly to userspace, any wrong macro here corrupts DSP programming rather than just a mixer label.
- Study notes: the header shows why `tas571x.c` needs custom multiword I/O: many DSP coefficient registers are logically 20-byte payloads mapped at single register indices.

## `sources/bpf-next/sound/soc/codecs/tas5720.c`
- Purpose: mono ASoC amplifier driver for TAS5720, TAS5720A-Q1, and TAS5722, with per-variant mute/volume/TDM handling and periodic fault recovery.
- Important symbols/configuration: `enum tas572x_type` selects variant behavior; `tas5720_data` holds regmap, supplies, delayed fault work, and cached last fault bits; `tas5720_set_dai_fmt()` maps I2S/LEFTJ/DSP_A/DSP_B into supported serial modes; `tas5720_set_dai_tdm_slot()` handles mono slot selection and TAS5722 slot-width control; `tas5720_fault_check_work()` polls, reports, and clears latched faults.
- Dependencies: per-variant register macros from `tas5720.h`, regmap I2C backend, regulators, ASoC DAI/component/DAPM APIs, delayed work.
- Integration role: probe creates a regmap sized by device variant, registers the matching component control set, and uses DAPM power events to move the chip in and out of shutdown while fault polling runs only during active playback.
- Risks: the driver deliberately tolerates device-ID mismatches with only a warning; fault handling is polling-based and always reschedules, so persistent hardware faults can generate recurring traffic/log noise; TAS5722 volume is split across two registers and custom get/set logic bypasses generic mixer helpers.
- Study notes: focus on the variant-specific branches in `set_dai_tdm_slot()`, `mute_soc_component()`, and probe-time component registration. The TAS5720A-Q1 has materially different mute/volume register layout from the base part.

## `sources/bpf-next/sound/soc/codecs/tas5720.h`
- Purpose: register/bitfield definitions for TAS5720, TAS5720A-Q1, and TAS5722.
- Important symbols/configuration: common register map (`TAS5720_*_REG`), TAS5722 extension registers, Q1-specific left/right volume registers, device IDs, serial format encodings, mute/TDM/analog-gain bitfields, and fault/status bits.
- Dependencies: used by `tas5720.c` to select per-variant register addresses and masks.
- Integration role: defines the low-level ABI for all mixer, DAI, power, and fault operations in the driver.
- Risks: same register number has different semantics across variants (`0x03` is `DIGITAL_CTRL2` vs `Q1_VOLUME_CTRL_CFG_REG`), so wrong variant selection in probe would misprogram the device badly.
- Study notes: read this header alongside the variant switches in `tas5720.c`; many of those branches exist solely because the register map diverges while the overall amplifier behavior stays similar.

## `sources/bpf-next/sound/soc/codecs/tas5805m.c`
- Purpose: simplified ASoC driver for TAS5805M that depends on a PPC3-generated DSP configuration blob and manages DSP boot timing around incoming I2S clocks.
- Important symbols/configuration: `dsp_cfg_preboot[]` is the fixed pre-boot register sequence; `tas5805m_volume[]` is a software volume-to-DSP-scale lookup table spanning -110 dB to +48 dB; `tas5805m_refresh()` writes undocumented DSP gain registers plus device mute/play state; `do_work()` delays, sends preboot writes, waits again, then sends the downloaded DSP config.
- Dependencies: firmware file `tas5805m_dsp_<name>.bin` named by `ti,dsp-config-name` DT property, regmap without caching, PVDD regulator, PDN GPIO, ASoC DAI/component/DAPM APIs, workqueue for deferred DSP startup.
- Integration role: probe powers the device carefully, holds PDN low long enough for address sampling, loads the binary DSP script, registers a playback-only codec, and later starts DSP configuration from the DAI trigger path once clocks are presumed stable.
- Risks: the driver relies on undocumented DSP volume registers and strict timing assumptions around stable I2S clocks; DSP config files are treated as raw register/value byte pairs with only basic length validation; non-devm component registration is intentional and removal order matters for safe PDN assertion.
- Study notes: this is less a conventional codec driver and more a timed firmware-script runner. The key behaviors are in `tas5805m_trigger()`, `do_work()`, and `tas5805m_dac_event()`.

## `sources/bpf-next/sound/soc/codecs/tas6424.c`
- Purpose: quad-channel ASoC amplifier driver for TAS6424 with TDM/I2S setup, GPIO-assisted mute/standby, regcache-backed power management, and recurring diagnostic fault polling.
- Important symbols/configuration: `tas6424_data` keeps supplies, regmap, optional `standby_gpio`/`mute_gpio`, and last-seen fault snapshots; `tas6424_hw_params()` encodes rate and slot width into `TAS6424_SAP_CTRL`; `tas6424_set_dai_tdm_slot()` enforces the hardware restriction that 4 contiguous slots must start at 0 or 4; `tas6424_fault_check_work()` polls channel/global/warn registers and clears faults by toggling `TAS6424_CLEAR_FAULT`.
- Dependencies: register/bit macros from `tas6424.h`, regmap, regulators, GPIO descriptors, delayed work, ASoC DAI/component/DAPM APIs.
- Integration role: probe gets supplies and GPIOs, resets the device, registers a 1-to-4-channel playback DAI, and uses bias-level transitions plus DAPM events to power rails, sync regcache, and schedule fault monitoring only while active.
- Risks: fault polling is software-timed and can miss transient conditions between checks; power-on behavior depends on whether external mute GPIO is present, which changes register mute semantics; `tas6424_set_dai_tdm_slot()` validates `tx_mask` and `rx_mask` asymmetrically via first/last slot logic, so caller expectations matter.
- Study notes: the file is cleanly split into ASoC data path setup, power/bias sequencing, and diagnostics. The DAI TDM constraints are stricter than a generic 4-channel amp and matter for machine driver integration.

## `sources/bpf-next/sound/soc/codecs/tas6424.h`
- Purpose: TAS6424 register map, rate/format capability macros, and bit definitions used by the driver.
- Important symbols/configuration: full register address map through `TAS6424_MISC_CTRL4`; SAP serial-format/rate macros; channel state encodings and aggregate play/hiz/mute/diag masks; fault/warn bit definitions and `TAS6424_CLEAR_FAULT`.
- Dependencies: consumed by `tas6424.c`.
- Integration role: encodes the control/status ABI for power, serial audio setup, diagnostics, and fault recovery.
- Risks: some comments are mislabeled (`TAS6424_GLOB_FAULT1_REG` repeated above unrelated groups), so readers should trust the macro names/register addresses more than the comment headers.
- Study notes: this header makes the driver’s fault polling readable; keep it open while following `tas6424_fault_check_work()` and the SAP/TDM setup callbacks.
