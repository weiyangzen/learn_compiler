## `sources/bpf-next/sound/soc/codecs/cs43130.c`
- Purpose: full ALSA SoC codec driver for Cirrus CS43130-family DACs (`CS43130`, `CS43131`, `CS43198`, `CS4399`) over I2C, covering clock/PLL setup, PCM/DoP/DSD DAIs, DAPM power sequencing, jack detect, impedance measurement, runtime PM, and regmap-backed register access.
- Important symbols/configuration:
  - `cs43130_reg_defaults`, `cs43130_regmap`, and register classification helpers define the cached register model.
  - Clocking path is centered on `cs43130_set_pll()`, `cs43130_pll_config()`, `cs43130_change_clksrc()`, `pll_ratio_table`, and the `clk_req`/`clk_mutex` reference counting in `cs43130_private`.
  - Audio interface setup is split across `cs43130_set_bitwidth()`, `cs43130_set_sp_fmt()`, `cs43130_hw_params()`, and `cs43130_dsd_hw_params()`.
  - DAPM event handlers (`cs43130_pcm_event`, `cs43130_dsd_event`, `cs43130_dac_event`, `cs43130_hpin_event`) encode vendor power/mute sequences with explicit delays.
  - Jack/impedance flow uses `cs43130_irq_thread()`, `cs43130_imp_meas()`, sysfs attrs (`hpload_*`), and per-device register sequences.
- Dependencies/integration:
  - Uses ALSA SoC core, DAPM, jack reporting, regmap, regulators, GPIO reset, runtime PM, completions/workqueues, and device properties/firmware nodes.
  - Pulls ABI-like register/mask/table definitions from `cs43130.h` and device-ID helper logic from `cirrus_legacy.h`.
  - Exposes four playback DAIs: ASP PCM, ASP DoP, XSP DoP, XSP DSD.
- Risks:
  - `cs43130_handle_device_data()` appears to invert the success check for `device_property_read_u16_array()`: on successful read it overwrites `ac_freq`/`dc_threshold` with defaults, so DT/ACPI custom values likely never take effect.
  - Removal cleanup is uneven: probe uses `sysfs_create_groups()` and allocates a workqueue, but remove tears down individual files and never destroys the workqueue.
  - `cs43130_imp_meas()` only handles HP-load sequences for `CS43130`/`CS43131`; if `dc_meas` is enabled on `CS4399`/`CS43198`, the default branch returns early after incrementing `clk_req`, which can leave clock state inconsistent.
  - Many control sequences rely on magic undocumented `DXD*` writes and fixed sleeps; behavior is highly silicon- and timing-sensitive.
- Study notes:
  - Read this as three layers: regmap/register model, DAI/clock negotiation, then analog/jack/impedance behavior.
  - The driver distinguishes “digital” vs “analog” component descriptors mainly by whether the extra analog DAPM widgets/routes are exposed.
  - The IRQ path is also the fallback state machine for XTAL/PLL readiness and headphone load measurements.

## `sources/bpf-next/sound/soc/codecs/cs43130.h`
- Purpose: register map, bitfields, clock/rate lookup tables, DAI IDs, formats, supply names, and the private driver state for `cs43130.c`.
- Important symbols/configuration:
  - Register addresses span 24-bit regmap space (`CS43130_FIRSTREG`..`CS43130_LASTREG`) with many vendor-private `DXD*` locations.
  - Core enums: `cs43130_dsd_src`, `cs43130_asp_rate`, `cs43130_mclk_src_sel`, `cs43130_mclk_int_freq`, `cs43130_xtal_ibias`, `cs43130_dai_id`.
  - Clock-generation tables `cs43130_{16,32,48,64}_clk_gen[]` are the source for serial-port numerator/denominator programming.
  - `cs43130_private` is the integration hub: regmap/regulators/GPIO, clock state, per-DAI format state, HP-load measurements, workqueue, and jack object.
- Dependencies/integration:
  - Depends on ALSA PCM format bit definitions, jack constants, Linux math helper `u16_fract`, and internal headers like `arizona` are not involved here.
  - This header is effectively the ABI contract between the driver logic and the hardware register layout.
- Risks:
  - Large amounts of hardware behavior are encoded as raw constants/macros; mistakes in shifts/masks would silently misprogram hardware.
  - `DXD*` names are opaque, so debugging depends on correlating with vendor documentation not shown here.
- Study notes:
  - Use this file as the lookup sheet while reading `cs43130.c`.
  - The `cs43130_clk_gen` tables are especially important for understanding why only specific frame sizes and sample-rate combinations are accepted.

## `sources/bpf-next/sound/soc/codecs/cs4341.c`
- Purpose: small ASoC DAC driver for CS4341A, supporting either I2C or SPI transport with a shared regmap-backed codec implementation.
- Important symbols/configuration:
  - `cs4341_set_fmt()` only accepts codec-slave, non-inverted clocking, and I2S/Left-Justified/Right-Justified data formats.
  - `cs4341_hw_params()` maps ALSA sample format plus stored DAI format to `CS4341_REG_MODE2` DIF bits.
  - `cs4341_mute()` toggles mute bits independently on `VOLA`/`VOLB`.
  - `cs4341_priv` embeds a per-instance `regmap_config`, allowing probe-time differences between I2C (`8-bit reg`) and SPI (`16-bit reg`, `write_flag_mask=0x20`).
- Dependencies/integration:
  - Hooks into ALSA controls/DAPM/component registration and Linux I2C/SPI/regmap subsystems.
  - DT match is `"cirrus,cs4341a"` for both buses.
- Risks:
  - No explicit default initialization of `fmt`; if `hw_params` runs before `set_fmt`, it falls into the default error path.
  - SPI marks all registers unreadable via `cs4341_reg_readable()`, so regcache is effectively write-only there.
  - DAPM routes include `"DAC Playback" -> "OutA"/"OutB"` in addition to `"OutA"/"OutB" -> "HiFi DAC"`; it works as a graph description, but is slightly unintuitive to read.
- Study notes:
  - This is a good contrast with `cs43130.c`: minimal clocking logic, no PM/runtime/jack work, and very transport-focused probe code.
  - The main hardware policy is “derive DIF mode from ALSA format + DAI format, then update one register field.”

## `sources/bpf-next/sound/soc/codecs/cs4349.c`
- Purpose: ASoC DAC driver for CS4349 over I2C, with simple format selection, mute/volume/mixer controls, reset GPIO handling, and runtime PM.
- Important symbols/configuration:
  - `cs4349_private` stores only regmap, reset GPIO, current DAI mode, and last sample rate.
  - `cs4349_set_dai_fmt()` accepts I2S/Left-J/Right-J and caches the mode.
  - `cs4349_pcm_hw_params()` translates cached mode plus `params_width()` into register DIF values written to `CS4349_MODE`.
  - Controls expose chip mixer/de-emphasis/ramp/filter/power features directly through macros from `cs4349.h`.
  - Runtime PM uses `CS4349_MISC.PWR_DWN`, regcache cache-only mode, and reset GPIO assertion/deassertion.
- Dependencies/integration:
  - Uses ASoC component/DAI/DAPM APIs, I2C/regmap, GPIO reset, and runtime PM.
  - Register and field macros come from `cs4349.h`.
- Risks:
  - No device-ID verification in probe; successful I2C/regmap communication is enough to register the codec.
  - `rate` is stored in `cs4349_private` but not used in visible code.
  - `runtime_resume()` ignores the return value of `regcache_sync()`.
- Study notes:
  - This driver is structurally similar to `cs4341.c` but adds runtime PM and a richer control surface.
  - Format handling is narrow: Right-Justified only supports 16- or 24-bit sample widths in visible code.

## `sources/bpf-next/sound/soc/codecs/cs4349.h`
- Purpose: register definitions and bitfield macros for CS4349, including digital interface format, de-emphasis, channel mixing, mute/ramp/filter, and power-down controls.
- Important symbols/configuration:
  - Register block is compact: `CS4349_CHIPID` through `CS4349_MISC`.
  - `MODE_FORMAT(x)`, `DIF_*`, `DEM_*`, `FM_*` define the major control encodings used by the driver.
  - `CHMIX_MASK`, `MUTE_AB_MASK`, `SR_ZC_MASK`, and `PWR_DWN` back the ALSA controls and PM path.
- Dependencies/integration:
  - Pure companion header for `cs4349.c`; no state structs beyond macros/constants.
- Risks:
  - Some comments mention functional mode frequency ranges, but the visible driver does not enforce them.
- Study notes:
  - Use this file to decode the user-visible ALSA controls in `cs4349.c`.
  - It also shows unused capabilities such as TDM DIF values that the current driver does not expose.

## `sources/bpf-next/sound/soc/codecs/cs47l15.c`
- Purpose: large platform-driver codec integration for CS47L15 within the Madera family, exposing analog inputs, outputs, mixers, DSP, ISRC/ASRC-style blocks, compressed DSP trace, and rich DAPM graphs.
- Important symbols/configuration:
  - `struct cs47l15` wraps `madera_priv`, two FLL descriptors, and an `in1_lp_mode` policy bit.
  - `cs47l15_adsp_power_ev()` synchronizes DSP power-up with current DSP clock and delegates to `wm_adsp_early_event()`.
  - `cs47l15_in1_adc_get/put()` implement a custom low-power mode switch by reprogramming oversampling and bias registers.
  - `cs47l15_snd_controls`, the generated `MADERA_*` enums/widgets/routes, and `cs47l15_dapm_widgets/routes` expose most of the signal-routing surface.
  - Compressed-audio integration is via `cs47l15_open()`, `cs47l15_adsp2_irq()`, `cs47l15_compress_ops`, and a DSP-trace DAI.
  - Probe initializes Madera core helpers, overheat handling, DSP region descriptors, DSP IRQ/wake handling, FLLs, DAIs, and digital VU bits.
- Dependencies/integration:
  - Heavily depends on the Madera core/IRQ/register definitions and WM ADSP infrastructure (`madera.h`, `wm_adsp.h`, MFD Madera headers).
  - Registered as a platform child of a parent `madera` device, not as a direct bus codec.
- Risks:
  - The file relies extensively on macro-generated controls/routes; understanding effective routing requires following Madera helper macros outside this prompt.
  - Compressed stream open only recognizes `"cs47l15-dsp-trace"`; any mismatch in codec DAI naming breaks the path.
  - Many probe/remove steps are ordered resource-management sequences; partial-failure behavior is correct-looking but complex.
- Study notes:
  - Read this as a Madera configuration layer, not a standalone hardware driver.
  - The most custom logic here is limited: IN1 LP-mode switching, DSP clock event glue, compressed-stream selection, and probe/remove orchestration.

## `sources/bpf-next/sound/soc/codecs/cs47l24.c`
- Purpose: Arizona-family platform codec driver for CS47L24, wiring up FLLs, AIFs, DSP2/DSP3, ASRC/ISRC, voice-trigger/trace compressed streams, mixers, outputs, and DAPM.
- Important symbols/configuration:
  - `cs47l24_priv` holds `arizona_priv` plus two FLL descriptors.
  - `cs47l24_adsp_power_ev()` reads current SYSCLK state and programs ADSP clocking before ADSP early events.
  - Large `cs47l24_snd_controls` and macro-expanded enums/widgets/routes define the codec surface.
  - `cs47l24_set_fll()` multiplexes four FLL control IDs: direct FLL1/FLL2 and their refclk modes.
  - DAIs include three AIFs plus separate CPU/DSP capture DAIs for voice control and audio trace.
  - `cs47l24_open()` maps codec DAI names to ADSP instance 2 (voice control) or 1 (trace); `cs47l24_adsp2_irq()` services both and raises an Arizona voice-trigger notifier.
  - Probe initializes ADSP instances, FLL multipliers, fixed sample rates for SR2/SR3, DAIs, VU bits, IRQs, common Arizona helpers, and component registration.
- Dependencies/integration:
  - Built tightly on Arizona core helpers (`arizona.h`, MFD Arizona headers) and WM ADSP.
  - Platform-driver child of an Arizona MFD parent.
- Risks:
  - Compressed-stream routing again depends on exact DAI names.
  - Probe returns immediately on `arizona_request_irq()` failure after enabling runtime PM; visible error path does not undo PM enable before returning.
  - Like `cs47l15.c`, much behavior is macro-generated and requires external Arizona helper definitions to fully trace.
- Study notes:
  - This is a family-integration file more than a chip-from-scratch driver.
  - Compared with `cs47l15.c`, it adds a second ADSP instance, ASRC blocks, and explicit voice-trigger notification plumbing.

## `sources/bpf-next/sound/soc/codecs/cs47l24.h`
- Purpose: tiny companion header defining CS47L24-specific FLL selector IDs used by `cs47l24_set_fll()`.
- Important symbols/configuration:
  - `CS47L24_FLL1`, `CS47L24_FLL2`, `CS47L24_FLL1_REFCLK`, `CS47L24_FLL2_REFCLK`.
- Dependencies/integration:
  - Includes `arizona.h`; otherwise it exists purely to keep FLL ID constants local to this codec.
- Risks:
  - None visible beyond its dependence on caller/DAI glue using the same numeric IDs.
- Study notes:
  - This file is only meaningful alongside `cs47l24.c`; all substantive behavior lives there.
