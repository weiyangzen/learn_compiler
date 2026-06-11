## `sources/bpf-next/sound/soc/codecs/tlv320aic32x4-clk.c`
- Purpose: implements a Linux common-clock tree for TLV320AIC32x4/TAS2505 family parts, exposing PLL, codec input mux, ADC/DAC dividers, and BCLK divider as `clk_hw` instances backed by regmap.
- Important symbols: `struct clk_aic32x4`, `struct clk_aic32x4_pll_muldiv`, `struct aic32x4_clkdesc`, `aic32x4_clkdesc_array`, PLL helpers (`clk_aic32x4_pll_*`), divider helpers (`clk_aic32x4_div_*`), and exported `aic32x4_register_clocks()`.
- Dependencies/integration: depends on `regmap`, common clock framework, and register definitions from `tlv320aic32x4.h`; core codec code later fetches clocks by the registered names (`pll`, `codec_clkin`, `ndac`, `mdac`, `nadc`, `madc`, `bdiv`).
- Risks: `clk_aic32x4_pll_get_parent()` reads `AIC32X4_PLLPR` while `set_parent()` writes `AIC32X4_CLKMUX`, so parent reporting appears inconsistent with programming; `aic32x4_register_clocks()` ignores per-clock registration failures and always returns `0`; divider encoding relies on the implicit hardware convention that `0` means divide-by-128.
- Study notes: the clock tree is purely software-described here rather than DT-described; the registration-time parent override for `mclk_name` preserves older DT behavior.

## `sources/bpf-next/sound/soc/codecs/tlv320aic32x4-i2c.c`
- Purpose: I2C transport glue for the AIC32x4 core driver.
- Important symbols: `aic32x4_i2c_probe()`, `aic32x4_i2c_remove()`, `aic32x4_i2c_id`, `aic32x4_of_id`, `aic32x4_i2c_driver`.
- Dependencies/integration: clones `aic32x4_regmap_config`, sets 8-bit register/value addressing, creates a regmap with `devm_regmap_init_i2c()`, derives `enum aic32x4_type` from match data, then calls shared `aic32x4_probe()`.
- Risks: no file-local error handling for regmap init, relying on `aic32x4_probe()` to reject `ERR_PTR`; OF table includes TAS2505, so DT variant selection depends on match-data plumbing being correct.
- Study notes: this file is intentionally thin; almost all functional behavior lives in `tlv320aic32x4.c`.

## `sources/bpf-next/sound/soc/codecs/tlv320aic32x4-spi.c`
- Purpose: SPI transport glue for the same core codec family.
- Important symbols: `aic32x4_spi_probe()`, `aic32x4_spi_remove()`, `aic32x4_spi_id`, `aic32x4_of_id`, `aic32x4_spi_driver`.
- Dependencies/integration: adjusts regmap for 7-bit register + 1 pad bit SPI framing and read flag `0x01`, then delegates to `aic32x4_probe()`.
- Risks: SPI IDs/OF table only cover `tlv320aic32x4` and `tlv320aic32x6`, unlike the I2C path which also includes TAS2505; that means variant coverage differs by bus in the visible code.
- Study notes: transport differences are limited to regmap framing and variant match tables.

## `sources/bpf-next/sound/soc/codecs/tlv320aic32x4.c`
- Purpose: main ASoC codec driver for TLV320AIC32x4/AIC32x6 and TAS2505, including controls, DAPM graph, clock programming, DT parsing, GPIO setup, regulator handling, and component registration.
- Important symbols: `struct aic32x4_priv`; exported `aic32x4_regmap_config`, `aic32x4_probe()`, `aic32x4_remove()`; DAI ops (`aic32x4_ops`); clock solver `aic32x4_setup_clocks()`; variant-specific component descriptors `soc_component_dev_aic32x4` and `soc_component_dev_aic32x4_tas2505`.
- Dependencies/integration: uses the clock names registered by `tlv320aic32x4-clk.c`; depends on regulators (`iov`, optional `ldoin`/`dv`/`av`), optional reset GPIO, DT `clock-names` lookup for `mclk`, and extensive ASoC control/DAPM APIs.
- Risks: `aic32x4_hw_params()` calls `aic32x4_setup_clocks()` and ignores its return value, so failed clock programming may not abort stream setup; many `clk_set_rate()`, `clk_set_parent()`, and component register writes ignore return codes; probe/component code duplicates large TAS2505/non-TAS2505 setup blocks; DT parsing only fills a subset of the private configuration fields.
- Study notes: the file contains two hardware workarounds explicitly documented in comments: ADC reset after capture and first-capture ADC power toggle; sample-rate support is driven by exhaustive search over NDAC/MDAC/NADC/MADC/DOSR/AOSR combinations against codec clock limits.

## `sources/bpf-next/sound/soc/codecs/tlv320aic32x4.h`
- Purpose: shared register/mask/type header for the AIC32x4 core, bus glue, and clock code.
- Important symbols: `enum aic32x4_type`, register map macros (`AIC32X4_REG`, `AIC32X4_*`), clock-related masks/shifts, power/micbias constants, divider limits, and exported function prototypes.
- Dependencies/integration: this is the ABI layer between transport files, core driver, and clock driver; register/page numbering mirrors the datasheet’s decimal page/register scheme.
- Risks: variant-specific registers are mixed into one namespace (`TAS2505_*` alongside AIC32x4); callers must gate usage by `type`; small naming inconsistencies like `AIC32x4_MICBIAS_MASK` and `AIC32X4_PLL_CLKIN_BCKL` are easy to trip over during maintenance.
- Study notes: `AIC32X4_DIV_MAX` plus `AIC32X4_DIV_MASK` implies the hardware’s special zero encoding for maximum divisor.

## `sources/bpf-next/sound/soc/codecs/tlv320aic3x-i2c.c`
- Purpose: I2C wrapper for the older TLV320AIC3x family.
- Important symbols: `aic3x_i2c_probe()`, `aic3x_i2c_remove()`, `aic3x_i2c_id`, `aic3x_of_id`, `aic3x_i2c_driver`.
- Dependencies/integration: sets 8-bit reg/value widths on top of shared `aic3x_regmap`, then calls `aic3x_probe()` with `i2c_get_match_data(i2c)`.
- Risks: OF match entries have no `.data`, so DT-only instantiation appears to collapse all variants to driver data `0` (`AIC3X_MODEL_3X`) in the visible code; that matters because the core driver changes widgets and register accesses by model.
- Study notes: unlike the AIC32x4 wrappers, this file relies on the match-data path much more heavily for variant identity.

## `sources/bpf-next/sound/soc/codecs/tlv320aic3x-spi.c`
- Purpose: SPI wrapper for TLV320AIC3x variants.
- Important symbols: `aic3x_spi_probe()`, `aic3x_spi_remove()`, `aic3x_spi_id`, `aic3x_of_id`, `aic3x_spi_driver`.
- Dependencies/integration: configures 7-bit + pad-bit SPI regmap and forwards to `aic3x_probe()` using `spi_get_device_id(spi)->driver_data`.
- Risks: probe uses the SPI device ID rather than OF match data; for OF-created devices this makes variant selection depend on SPI core modalias/device-id behavior rather than explicit `.data` entries in `aic3x_of_id`.
- Study notes: transport behavior is otherwise identical to the I2C path.

## `sources/bpf-next/sound/soc/codecs/tlv320aic3x.c`
- Purpose: full ASoC codec implementation for the AIC3x family, including variant-specific widget graphs, PLL programming, TDM delay support, power sequencing, regulator integration, and GPIO/reset handling.
- Important symbols: `struct aic3x_priv`, `aic3x_regmap`, `aic3x_hw_params()`, `aic3x_set_power()`, `aic3x_set_bias_level()`, `aic3x_set_dai_fmt()`, `aic3x_set_dai_tdm_slot()`, `aic3x_init()`, `aic3x_component_probe()`, `aic3x_probe()`.
- Dependencies/integration: built on regmap cacheing, bulk regulators (`IOVDD`, `DVDD`, `AVDD`, `DRVDD`), optional reset GPIO, DT properties (`ai3x-gpio-func`, `ai3x-micbias-vg`, `ai3x-ocmv`), and extensive variant-specific DAPM/control registration.
- Risks: `aic3x_probe()` calls `gpiod_set_consumer_name(aic3x->gpio_reset, ...)` without a visible NULL guard after `devm_gpiod_get_optional()`; OF variant matching is fragile because the wrapper files do not populate `.data`; several paths assume exact register/layout differences by `model`, so wrong model selection is high impact.
- Study notes: PLL setup first tries bypass mode via `pll_q`, then searches integer `(j,r,p)` settings, then fractional `d`; the power path is cache-centric, with `regcache_cache_only()` used aggressively while rails are off.

## `sources/bpf-next/sound/soc/codecs/tlv320aic3x.h`
- Purpose: register map, bitfield constants, model IDs, GPIO/headset enums, and core prototypes for the AIC3x family.
- Important symbols: model IDs `AIC3X_MODEL_*`, all codec register constants, format/power/mute bits, GPIO function enums, `enum aic3x_micbias_voltage`, and exported `aic3x_regmap`/probe/remove prototypes.
- Dependencies/integration: shared by both bus wrappers and the core driver; many control macros directly parameterize `SOC_*` helpers in `tlv320aic3x.c`.
- Risks: some register addresses are variant-overloaded (`CLASSD_CTRL` shares address space with mono path on other parts), so using constants without model checks is unsafe.
- Study notes: the header encodes the public DT-facing feature surface indirectly through enums/macros used in probe/configuration code.

## `sources/bpf-next/sound/soc/codecs/tlv320dac33.c`
- Purpose: monolithic I2C + ASoC driver for TLV320DAC33, including local register cache, power sequencing, FIFO-mode playback engine, IRQ/workqueue handling, and delay estimation.
- Important symbols: `struct tlv320dac33_priv`, FIFO state/mode enums, `dac33_prepare_chip()`, `dac33_calculate_times()`, `dac33_pcm_trigger()`, `dac33_dai_delay()`, `dac33_hard_power()`, `dac33_soc_probe()`, `dac33_i2c_probe()`.
- Dependencies/integration: uses raw I2C transfers instead of regmap; component `.read`/`.write` are cache-backed; depends on bulk regulators, optional reset GPIO, optional IRQ for FIFO modes, and ASoC DAPM events to kick playback preparation.
- Risks: power code treats `gpiod_set_value()` as if it returned an error code; FIFO-mode controls only appear when IRQ registration succeeds, so behavior changes materially with board wiring; only 44.1/48 kHz and 16/32-bit PCM are accepted; initialization order is strict by comment and therefore fragile to refactoring.
- Study notes: the driver models FIFO modes as a small state machine (`PREFILL`, `PLAYBACK`, `FLUSH`) serviced by IRQ timestamps plus a workqueue; bypass mode avoids most of that logic.

## `sources/bpf-next/sound/soc/codecs/tlv320dac33.h`
- Purpose: DAC33 register/bits header used by the monolithic driver.
- Important symbols: register addresses, FIFO threshold helpers (`DAC33_THRREG`), clock-source IDs (`TLV320DAC33_MCLK`, `TLV320DAC33_SLEEPCLK`), IRQ mode macros, and serial interface format fields.
- Dependencies/integration: directly drives all cache reads/writes and the FIFO/ASRC programming sequence in `tlv320dac33.c`.
- Risks: many fields are tightly packed and mode-dependent, especially the FIFO threshold registers and serial interface width/cycle fields; mistakes here would be silent but severe.
- Study notes: the header makes clear that the device exposes a 13-bit FIFO threshold namespace and a fairly rich ASRC/FIFO interrupt block.

## `sources/bpf-next/sound/soc/codecs/tpa6130a2.c`
- Purpose: ASoC driver for TPA6130A2/TPA6140A2 headphone amplifiers with simple DAPM-based power control.
- Important symbols: `struct tpa6130a2_data`, `tpa6130a2_power()`, `tpa6130a2_power_event()`, model-specific TLV controls, `tpa6130a2_component_probe()`, `tpa6130a2_probe()`.
- Dependencies/integration: relies on regmap caching, one supply regulator (`Vdd` or `AVdd` depending on model), an optional DT `power` GPIO, and DAPM supply events to power/sync the chip only when audio paths are active.
- Risks: OF match table has no `.data`, yet probe uses `i2c_get_match_data()` to choose between TPA6130A2 and TPA6140A2, so the visible code likely defaults variants incorrectly; `power_gpio` is optional but later used unconditionally; non-DT instantiation is rejected outright.
- Study notes: the driver intentionally powers the chip briefly during probe to read `TPA6130A2_REG_VERSION`, then powers it back down before registering the component.

## `sources/bpf-next/sound/soc/codecs/tpa6130a2.h`
- Purpose: small shared header for TPA6130A2 register addresses and bit definitions.
- Important symbols: control/volume/version registers, enable/mute bits, mode selection macros, and version mask.
- Dependencies/integration: used only by the amplifier driver; control bits directly map to the DAPM PGAs and volume kcontrols.
- Risks: model-specific behavior is not represented here; the core driver has to infer it from match data rather than header-level distinctions.
- Study notes: the register map is minimal, which matches the driver’s very small control surface.

## `sources/bpf-next/sound/soc/codecs/ts3a227e.c`
- Purpose: driver for the TS3A227E autonomous headset detect / button detect switch, exposing jack events through ASoC.
- Important symbols: `struct ts3a227e`, exported `ts3a227e_enable_jack_detect()`, threaded IRQ handler `ts3a227e_interrupt()`, `ts3a227e_parse_device_property()`, regmap config/helpers, and the component driver with `.set_jack`/`.get_jack_type`.
- Dependencies/integration: uses regmap over I2C, threaded IRQ, device properties (`ti,micbias`, debounce settings), and `snd_soc_jack_report()`/`snd_jack_set_key()` to map hardware buttons to Linux input keys.
- Risks: `ts3a227e_set_jack()` rejects `NULL` even though the exported API comment says a null jack can disable reporting; key-press detection is enabled when a mic is present but there is no visible symmetric disable on unplug; some register reads in the IRQ path ignore return codes.
- Study notes: boot-time jack status is polled after registration because the chip may not interrupt for an already-inserted headset.

## `sources/bpf-next/sound/soc/codecs/ts3a227e.h`
- Purpose: tiny public header exposing only `ts3a227e_enable_jack_detect()`.
- Important symbols: the single exported prototype.
- Dependencies/integration: this is the integration point for machine drivers that want headset/button events from the codec-switch component.
- Risks: none in-file beyond the narrow API surface; semantics are defined by the implementation file.
- Study notes: the header deliberately hides all register details.

## `sources/bpf-next/sound/soc/codecs/tscs42xx.c`
- Purpose: full ASoC driver for Tempo TSCS42xx codecs, with PLL management, coefficient RAM programming, large DSP control surface, and playback/capture DAPM graph.
- Important symbols: `struct tscs42xx`, coefficient RAM helpers (`write_coeff_ram`, `coeff_ram_get/put`, `COEFF_RAM_CTL`), PLL control tables (`struct pll_ctl`, `pll_ctls`, `set_pll_ctl_from_input_freq()`), DAI ops (`tscs42xx_hw_params`, `tscs42xx_set_dai_fmt`, `tscs42xx_set_dai_bclk_ratio`), and `tscs42xx_i2c_probe()`.
- Dependencies/integration: depends on an unseen local header `tscs42xx.h` for register definitions; uses regmap, a selected input clock (`xtal`, `mclk1`, or `mclk2`), extensive ASoC controls including raw byte controls for DSP coefficient RAM, and DAPM supply events to power PLLs and flush coefficient RAM.
- Risks: `set_dai_fmt()` only accepts codec-master/provider mode; `plls_locked()` treats any positive `R_PLLCTL0` read as success instead of checking explicit bits; coefficient writes are serialized but can still fail if PLLs are not locked/synced; supported clock inputs are hardcoded through a lookup table, so unsupported MCLK frequencies fail probe/setup.
- Study notes: the driver preinitializes coefficient RAM cache with normalization bytes, then lazily syncs it when DAC paths come up; sample rate support is split between 44.1k-derived and 48k-derived PLL outputs.
