## `sources/bpf-next/sound/soc/codecs/pcm186x-spi.c`
- SPI transport shim for the TI PCM1862/63/64/65 ADC family. It matches DT compatibles and SPI IDs, builds a `regmap` with `pcm186x_regmap`, then hands off to shared core init via `pcm186x_probe()`.
- Important symbols: `pcm186x_of_match`, `pcm186x_spi_id`, `pcm186x_spi_probe()`, `module_spi_driver(pcm186x_spi_driver)`. Dependencies are Linux SPI, OF matching, regmap SPI helpers, and the shared definitions in `pcm186x.h`.
- Integration/risk notes: all device-specific behavior lives in the core file; this file mainly selects `enum pcm186x_type` from `driver_data`. The visible core ignores the `irq` argument, so `spi->irq` is currently just forwarded, not used here.

## `sources/bpf-next/sound/soc/codecs/pcm186x.c`
- Main ASoC codec implementation for PCM186x ADCs: exposes controls/DAPM graphs, configures serial audio format and clocks, manages regulators and bias transitions, and exports shared `pcm186x_probe()`/`pcm186x_regmap`.
- Important symbols: `struct pcm186x_priv`, `pcm186x_hw_params()`, `pcm186x_set_fmt()`, `pcm186x_set_tdm_slot()`, `pcm186x_set_bias_level()`, `soc_codec_dev_pcm1863`, `soc_codec_dev_pcm1865`, `pcm186x_regmap`, `pcm186x_probe()`. Dependencies include regulator bulk APIs, regcache/regmap, and ASoC control/DAPM/DAI frameworks.
- Risks/study notes: `priv->is_tdm_mode` is only ever set true in `pcm186x_set_fmt()` and never explicitly cleared for I2S/Left-justified reconfiguration; `priv->tdm_offset += 1` for `DSP_A` can accumulate across repeated `.set_fmt()` calls. Clock-divider writes in provider mode assume `sysclk/(div_lrck*rate)` is valid, and the visible core never uses the passed `irq`.

## `sources/bpf-next/sound/soc/codecs/pcm186x.h`
- Shared ABI/header for the PCM186x family: declares chip variants, supported PCM rates/formats, paged register map layout, bit masks, and the exported core entry points.
- Important symbols: `enum pcm186x_type`, `PCM186X_RATES`, `PCM186X_FORMATS`, the large register namespace (`PCM186X_*`), and exported declarations `pcm186x_regmap` / `pcm186x_probe()`.
- Study notes: this header is the hardware contract for both the SPI wrapper and the core driver. Register numbering uses virtual page offsets (`PCM186X_PAGE_BASE(n)`), which explains the regmap range configuration in the core.

## `sources/bpf-next/sound/soc/codecs/pcm3008.c`
- Simple platform ASoC driver for the PCM3008 codec. It models DAC/ADC power control and DAC de-emphasis entirely through GPIOs, with fixed 16-bit stereo/mono PCM capabilities at 32/44.1/48 kHz.
- Important symbols: `struct pcm3008`, `pcm3008_dac_ev()`, `pcm3008_adc_ev()`, DAPM widgets/routes, `pcm3008_dai`, and `pcm3008_codec_probe()`. Dependencies are platform driver registration, GPIO descriptors, and ASoC DAPM.
- Risk/study note: the DAPM event callbacks fetch state from `component->dev->platform_data`, but probe stores the object with `platform_set_drvdata()` instead of populating `platform_data`. In the visible code, that makes the callback data source look inconsistent and potentially NULL.

## `sources/bpf-next/sound/soc/codecs/pcm3060-i2c.c`
- I2C transport wrapper for PCM3060. It allocates `struct pcm3060_priv`, attaches it to the `i2c_client`, creates an I2C regmap from `pcm3060_regmap`, then calls shared `pcm3060_probe()`.
- Important symbols: `pcm3060_i2c_probe()`, `pcm3060_i2c_id`, `pcm3060_of_match`, `pcm3060_i2c_driver`. Dependencies are Linux I2C, regmap I2C helpers, and the shared codec core/header.
- Integration note: all codec behavior is centralized in `pcm3060.c`; this file is purely bus plumbing plus module tables.

## `sources/bpf-next/sound/soc/codecs/pcm3060-spi.c`
- SPI transport wrapper for PCM3060, parallel to the I2C file. It allocates private state, stores it with `spi_set_drvdata()`, initializes SPI regmap access, and defers to `pcm3060_probe()`.
- Important symbols: `pcm3060_spi_probe()`, `pcm3060_spi_id`, `pcm3060_of_match`, `pcm3060_spi_driver`. Dependencies are SPI core, regmap SPI helpers, and the shared codec core.
- Study note: transport symmetry with the I2C wrapper means the functional behavior should be identical above the regmap layer.

## `sources/bpf-next/sound/soc/codecs/pcm3060.c`
- Shared PCM3060 codec core. It implements one playback DAI and one capture DAI, basic format/clock programming, mixer controls for master playback/capture gain/mute, DAPM topology, regmap defaults, and DT parsing for single-ended output mode.
- Important symbols: `pcm3060_set_sysclk()`, `pcm3060_set_fmt()`, `pcm3060_hw_params()`, `pcm3060_dai[]`, `pcm3060_dapm_controls`, `pcm3060_regmap`, `pcm3060_probe()`. Dependencies are ASoC DAI ops, TLV controls, regmap caching, and DT boolean parsing.
- Risks/study notes: provider-mode ratio support is limited to a fixed set of SCLK/sample-rate ratios; if `sclk_freq` was never set, provider-mode `hw_params()` falls into the “unsupported ratio” path. Several `regmap_update_bits()` calls ignore return codes, so bus/register failures can be silent in normal configuration paths.

## `sources/bpf-next/sound/soc/codecs/pcm3060.h`
- Header defining PCM3060 register addresses, bit fields, DAI IDs, clock-source selectors, and the shared private structures used by the transport wrappers and core.
- Important symbols: `PCM3060_DAI_ID_DAC`, `PCM3060_DAI_ID_ADC`, `PCM3060_CLK_DEF/CLK1/CLK2`, `struct pcm3060_priv_dai`, `struct pcm3060_priv`, register constants `PCM3060_REG64`..`PCM3060_REG73`, and `pcm3060_probe()`.
- Study note: this is the driver’s low-level ABI. It also declares `pcm3060_remove()`, but that symbol is not implemented in the visible subset.

## `sources/bpf-next/sound/soc/codecs/pcm3168a-i2c.c`
- I2C front-end for PCM3168A. It creates the bus regmap, forwards probe to `pcm3168a_probe()`, and forwards removal to `pcm3168a_remove()`.
- Important symbols: `pcm3168a_i2c_probe()`, `pcm3168a_i2c_remove()`, ID/ACPI/OF match tables, `pm_ptr(&pcm3168a_pm_ops)`. Dependencies are I2C, ACPI/OF device matching, regmap, and the shared codec core.
- Integration note: this wrapper is intentionally thin; power management behavior is delegated to the core PM ops.

## `sources/bpf-next/sound/soc/codecs/pcm3168a-spi.c`
- SPI front-end for PCM3168A with the same role as the I2C file: create regmap, call core probe/remove, expose DT matching, and bind runtime PM ops from the core.
- Important symbols: `pcm3168a_spi_probe()`, `pcm3168a_spi_remove()`, `pcm3168a_spi_id`, `pcm3168a_of_match`, `pcm3168a_spi_driver`.
- Study note: the bus files are interchangeable shells around the shared ASoC implementation; all format/TDM/power logic is elsewhere.

## `sources/bpf-next/sound/soc/codecs/pcm3168a.c`
- Full ASoC implementation for a multichannel DAC/ADC codec: rich mixer control set, DAPM graph, provider/consumer DAI handling, TDM slot handling, format restrictions, runtime PM, reset sequencing, regulator/clock management, and regmap defaults.
- Important symbols: `struct pcm3168a_priv`, `struct pcm3168a_io_params`, `pcm3168a_set_dai_fmt()`, `pcm3168a_set_tdm_slot()`, `pcm3168a_hw_params()`, `pcm3168a_probe()`, `pcm3168a_remove()`, `pcm3168a_pm_ops`, `pcm3168a_regmap`. Dependencies span clocks, GPIO reset, regulators, runtime PM, regcache, and ASoC DAI auto-selectable formats.
- Risks/study notes: the driver mutates per-instance DAI capability copies (`dai_drv`) based on format/TDM setup, which is powerful but worth tracing carefully. Some configuration writes ignore return values, and `set_dai_sysclk()` validates only frequency/rate-setting, not `clk_id` semantics.

## `sources/bpf-next/sound/soc/codecs/pcm3168a.h`
- Register/bitfield header for PCM3168A plus exported probe/remove/PM/regmap declarations.
- Important symbols: register definitions `PCM3168A_RST_SMODE` through `PCM3168A_ADC_VOL_CHAN_START`, masks/shifts for DAC/ADC format/power/volume fields, and external declarations `pcm3168a_pm_ops`, `pcm3168a_regmap`, `pcm3168a_probe()`, `pcm3168a_remove()`.
- Study note: the header exposes a compact but complete device register ABI, and the core relies on these masks heavily in `hw_params()` and control definitions.

## `sources/bpf-next/sound/soc/codecs/pcm5102a.c`
- Minimal platform codec driver for PCM5102A. It only registers a playback DAI with fixed stereo capability and no software controls or bus transactions.
- Important symbols: `pcm5102a_dai`, `soc_component_dev_pcm5102a`, `pcm5102a_probe()`, `pcm5102a_of_match`, `module_platform_driver`.
- Risks/study notes: this driver assumes the part is largely hardware-configured externally; there is no explicit clocking, mute, power, or regmap logic in the visible implementation.

## `sources/bpf-next/sound/soc/codecs/pcm512x-i2c.c`
- I2C transport for PCM512x/PCM514x/TAS575x variants. It clones the shared regmap config, sets the I2C read/write flag masks to `0x80` for auto-increment, then calls the shared probe/remove logic.
- Important symbols: `pcm512x_i2c_probe()`, local `config = pcm512x_regmap`, I2C/OF/ACPI match tables, `pm_ptr(&pcm512x_pm_ops)`.
- Integration note: the only protocol-specific behavior here is the MSB auto-increment flag adjustment; all codec logic is in `pcm512x.c`.

## `sources/bpf-next/sound/soc/codecs/pcm512x-spi.c`
- SPI transport companion for PCM512x. It initializes the shared SPI regmap and forwards to `pcm512x_probe()`/`pcm512x_remove()`.
- Important symbols: `pcm512x_spi_probe()`, `pcm512x_spi_remove()`, SPI/OF match tables, `pcm512x_spi_driver`.
- Study note: unlike the I2C wrapper, there is no per-bus regmap flag tweak; the shared `pcm512x_regmap` is used directly.

## `sources/bpf-next/sound/soc/codecs/pcm512x.c`
- Large PCM512x family core: handles regulators and optional SCLK, PLL/divider solving, provider/slave startup constraints, mute and volume controls, DAPM, paged regmap, DT parsing for `pll-in`/`pll-out`, TAS575x-specific PLL forcing, and runtime PM suspend/resume.
- Important symbols: `struct pcm512x_priv`, PLL helper chain (`pcm512x_find_sck()`, `pcm512x_find_pll_coeff()`, `pcm512x_set_dividers()`), DAI ops (`startup`, `hw_params`, `set_fmt`, `set_bclk_ratio`, `mute_stream`), `pcm512x_component_driver`, `pcm512x_regmap`, `pcm512x_probe()/remove()`, `pcm512x_pm_ops`. Dependencies are extensive: clocks, regulators with notifiers, regcache, runtime PM, GCD math, OF parsing, and ASoC constraints/control APIs.
- Risks/study notes: the clock tree solver is the critical logic to understand. The custom “Digital Playback Switch” state machine is subtle and the visible `put` logic toggles bits when current and requested states match, which looks error-prone; `startup_master()` also allocates devm-backed constraint objects per startup call, so repeated opens can accumulate small permanent allocations.

## `sources/bpf-next/sound/soc/codecs/pcm512x.h`
- Hardware ABI header for the PCM512x family. It defines virtual paged register addressing, register constants, field masks/shifts, GPIO/clock mux encodings, and exported core declarations.
- Important symbols: page helpers `PCM512x_VIRT_BASE/PAGE_BASE`, the register namespace (`PCM512x_RESET` … `PCM512x_FLEX_B`), clock/mute/power field masks, and `pcm512x_pm_ops`, `pcm512x_regmap`, `pcm512x_probe()`, `pcm512x_remove()`.
- Study note: the paged-address scheme here directly matches the regmap `range_cfg` in the core and is central to understanding why the wrappers can share one regmap definition across I2C and SPI.

## `sources/bpf-next/sound/soc/codecs/pcm6240.c`
- Generic I2C ASoC driver for a broad TI “PCM6240 family” subset. It supports multi-device aggregation on one logical codec, dynamically generates per-device/per-channel mixer controls, parses an external REGBIN firmware/profile format, and applies profile blocks on stream mute/unmute.
- Important symbols: device ID table `pcmdevice_i2c_id`, gain-control templates and `pcmdev_gain_ctl_info`, low-level multi-device helpers (`pcmdev_change_dev()`, `pcmdev_dev_read()`, `pcmdev_dev_update_bits()`), REGBIN parsers (`pcmdev_regbin_ready()`, `pcmdevice_add_config()`), block executors (`pcmdevice_process_block()` and subcommands), profile control handlers, `pcmdevice_mute()`, `pcmdevice_hw_params()`, and `pcmdevice_i2c_probe()`. Dependencies include firmware loading, unaligned big-endian parsing, regmap page windows, OF address/IRQ helpers, GPIO reset, and ASoC component/control APIs.
- Risks/study notes: this file’s key design is unusual: it reuses one `i2c_client`/regmap while mutating `client->addr` to target several devices, so serialization via `codec_lock` is important. Firmware checksum fields are parsed but not verified; IRQs are never requested in the visible code, yet `pcmdevice_remove()` may call `free_irq()` on any nonzero `irq` value, including negative `of_irq_get()` results.

## `sources/bpf-next/sound/soc/codecs/pcm6240.h`
- Shared family header describing supported chip IDs, REGBIN protocol structures, register-address macros, control metadata, firmware block types, and PCM capability constants.
- Important symbols: `enum pcm_device`, `PCMDEVICE_MAX_I2C_DEVICES`, `PCMDEVICE_REG(page, reg)`, register constants for multiple chip families, firmware command tags `PCMDEVICE_CMD_*`, `enum pcmdevice_bin_blk_type`, `struct pcmdevice_regbin_hdr`, `struct pcmdevice_block_data`, `struct pcmdevice_config_info`, `struct pcmdevice_priv`, and mixer-control descriptors.
- Study note: this file is effectively the driver’s on-disk firmware ABI plus its multi-device runtime model. Understanding the REGBIN structures is necessary to follow `pcm6240.c`.

## `sources/bpf-next/sound/soc/codecs/peb2466.c`
- SPI ASoC driver for Infineon PEB2466 with three major subsystems: custom SPI/regmap access for the device’s XOP/SOP/COP command model, a 4-channel telephony-style codec interface with tone generators and filter programming, and a GPIO controller exposing chip pins/signals.
- Important symbols: low-level SPI helpers (`peb2466_write_byte/read_byte/write_buf()`), regmap callbacks and `peb2466_regmap_config`, DAI ops (`peb2466_dai_set_tdm_slot()`, `peb2466_dai_set_fmt()`, `peb2466_dai_hw_params()`, `startup()`), reset/init paths (`peb2466_reset_audio()`, `peb2466_component_probe()`), firmware TLV parser stack (`peb2466_fw_parse_*`, `peb2466_fw_parse()`, `peb2466_load_coeffs()`), and GPIO chip operations/cache helpers. Dependencies include SPI DMA-safe buffers, clocks, reset GPIO, firmware loader, unaligned big-endian parsing, regmap, ASoC DAPM/controls, and GPIOLIB.
- Risks/study notes: the driver only supports 8 kHz, 8-bit A-law/µ-law streams and requires TDM slot assignment to expose usable channel counts. Firmware parsing is strict and tag-driven; audio filter coefficients are written via COP commands outside normal regmap register semantics, while GPIO state needs a software cache because device reads expose input signals but writes drive different outputs.
