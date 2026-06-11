## `sources/bpf-next/sound/soc/codecs/wm8510.c`
- Purpose: ASoC codec driver for WM8510 with mixer controls, DAPM graph, DAI format/clocking hooks, and both I2C/SPI transports.
- Important symbols: `wm8510_reg_defaults` and `wm8510_regmap` define a 7-bit/9-bit cached register model; `wm8510_snd_controls`, DAPM widgets/routes, and `wm8510_dai_ops` expose the ALSA control/data-plane API.
- Clocking: `pll_factors()`, `wm8510_set_dai_pll()`, and `wm8510_set_dai_clkdiv()` program PLLN/PLLK* and divider fields; `wm8510_pcm_hw_params()` maps sample width/rate into `WM8510_IFACE` and `WM8510_ADD`.
- Power/integration: `wm8510_set_bias_level()` handles VMID/BIAS ramping, cache sync on OFF->STANDBY, and power register shutdown; probe path resets the chip and registers a single `"wm8510-hifi"` DAI.
- Dependencies: Linux regmap, ALSA SoC core/DAPM, optional `CONFIG_I2C` and `CONFIG_SPI_MASTER`, DT compatible `"wlf,wm8510"`, register definitions from `wm8510.h`.
- Risks/study notes: PLL state is global (`static struct pll_ pll_div`) rather than per-device; `wm8510_set_dai_fmt()` uses raw bit literals instead of field macros; `wm8510_pcm_hw_params()` has no explicit unsupported-width error path and silently leaves default 16-bit formatting.

## `sources/bpf-next/sound/soc/codecs/wm8510.h`
- Purpose: Register map and clock-divider constants for the WM8510 driver.
- Important symbols: register addresses (`WM8510_POWER1`, `WM8510_IFACE`, `WM8510_PLLN`, etc.), divider IDs (`WM8510_OPCLKDIV`..`WM8510_BCLKDIV`), and encoded divider values (`WM8510_MCLKDIV_*`, `WM8510_BCLKDIV_*`).
- Integration role: This header is the bit/offset contract consumed by `wm8510.c` for register I/O, DAI clock programming, and component controls.
- Dependencies: Pure macro/header surface; no code except legacy `wm8510_setup_data`.
- Risks/study notes: Mostly raw register constants with limited field-level masks, so the `.c` file relies on magic masks/bit patterns; `wm8510_setup_data` looks legacy and is not used in the visible driver.

## `sources/bpf-next/sound/soc/codecs/wm8523.c`
- Purpose: ASoC DAC driver for WM8523 over I2C with regulator-managed power, constrained sample-rate handling, controls, and simple DAPM outputs.
- Important symbols: `wm8523_priv` carries `sysclk`, supply handles, and a runtime-built `snd_pcm_hw_constraint_list`; `wm8523_controls` expose DAC volume/deemphasis/ZC/ramp features.
- Clocking: `wm8523_set_dai_sysclk()` derives supported sample rates from `lrclk_ratios`; `wm8523_hw_params()` validates MCLK/fs and optionally chooses BCLK/fs when the codec is clock master.
- Power/integration: `wm8523_set_bias_level()` sequences regulator enable, regcache sync, staged `SYS_ENA` power states, and power-down delay; probe verifies `DEVICE_ID`, reads revision, resets by writing `WM8523_DEVICE_ID`, then registers one playback DAI.
- Dependencies: I2C only, regmap 8-bit/16-bit, bulk regulators `"AVDD"`/`"LINEVDD"`, DT compatible `"wlf,wm8523"`, field macros from `wm8523.h`.
- Risks/study notes: ID-mismatch logging prints `ret` instead of the read `val`; rate constraint storage increments `count` but reuses array slots by loop index, which is safe here only because `WM8523_NUM_RATES` matches the ratio table size.

## `sources/bpf-next/sound/soc/codecs/wm8523.h`
- Purpose: Generated-style register and field macro header for WM8523.
- Important symbols: complete register list through `WM8523_ZERO_DETECT` and masks/shifts for AIF, power, DAC gain, and zero-detect fields.
- Integration role: Supplies field masks used by `wm8523.c` for `update_bits()`, DAI format selection, sysclk/rate programming, and ID/revision parsing.
- Dependencies: Header-only ABI for the driver.
- Risks/study notes: Much richer than older Wolfson headers in this set; useful for auditing bit usage because the `.c` file still mixes macros with raw literals.

## `sources/bpf-next/sound/soc/codecs/wm8524.c`
- Purpose: Minimal platform codec driver for WM8524, using only GPIO mute control plus rate validation against externally supplied MCLK.
- Important symbols: `wm8524_priv` stores `mute` GPIO and derived rate constraints; DAI ops implement `startup`, `shutdown`, `set_sysclk`, `set_fmt`, `mute_stream`, and `hw_params`.
- Clocking/integration: `wm8524_set_dai_sysclk()` derives legal LRCLK values from `lrclk_ratios`; `wm8524_set_fmt()` accepts only slave I2S normal polarity; DAPM is just DAC to `LINEVOUTL/R`.
- Dependencies: platform bus, `gpiod_get("wlf,mute", GPIOD_OUT_LOW)`, ALSA SoC, DT compatible `"wlf,wm8524"`.
- Risks/study notes: No regmap because the part appears GPIO-controlled only; startup unconditionally drives mute high and shutdown low, so mute semantics depend on board wiring and naming convention.

## `sources/bpf-next/sound/soc/codecs/wm8580.c`
- Purpose: Multichannel ASoC driver for WM8580/WM8581 with dual DAIs, per-variant DAC count, PLLA/PLLB support, regulators, rich controls, and DAPM routing.
- Important symbols: local register defines, `wm8580_priv`, `wm8580_driver_data`, `wm8580_snd_controls`/`wm8581_snd_controls`, DAI array for playback (`PAIFRX`) and capture (`PAIFTX`).
- Clocking: `pll_factors()` chooses postscale/freqmode/prescale for ~90-100 MHz PLL operation; `wm8580_set_dai_pll()`, `wm8580_set_sysclk()`, `wm8580_set_dai_clkdiv()`, and `wm8580_paif_hw_params()` together select source PLL/MCLK, program AIF format/word length, and DAC oversampling.
- Power/integration: `wm8580_probe()` conditionally adds WM8581-only controls/widgets/routes, enables `"AVDD"`, `"DVDD"`, `"PVDD"`, resets the part, and component remove disables supplies; bias handling toggles master power and VMID behavior.
- Dependencies: I2C regmap, regulator bulk API, match data from OF or I2C ID, ALSA control/DAPM core, `wm8580.h` for public clock/DAI IDs.
- Risks/study notes: Register definitions live in the `.c`, not the header; `WM8580_AIF_CLKSRC_PLLA` and `WM8580_AIF_CLKSRC_PLLB` are both defined as `0x40` in visible code, which is suspicious and worth verifying against the datasheet.

## `sources/bpf-next/sound/soc/codecs/wm8580.h`
- Purpose: Public constants for WM8580 PLL IDs, clock-source selectors, and DAI indices.
- Important symbols: `WM8580_PLLA/B`, `WM8580_MCLK`, `WM8580_CLKOUTSRC`, `WM8580_CLKSRC_*`, `WM8580_DAI_PAIFRX/PAIFTX`.
- Integration role: Small control-plane ABI consumed by machine drivers and `wm8580.c` DAI ops for `set_pll()`, `set_clkdiv()`, and `set_sysclk()`.
- Risks/study notes: Header is intentionally thin; all register-level detail stays private to the implementation file.

## `sources/bpf-next/sound/soc/codecs/wm8711.c`
- Purpose: ASoC playback-only codec driver for WM8711 with cached regmap, simple mixer path, sysclk/rate table lookup, and I2C/SPI support.
- Important symbols: `wm8711_priv` stores regmap and `sysclk`; `coeff_div[]` maps legal MCLK/rate pairs to SRATE fields; controls expose playback volume/ZC.
- Data/power path: `wm8711_hw_params()` picks SRATE bits and sample width, `wm8711_pcm_prepare()` asserts `ACTIVE`, `wm8711_shutdown()` clears it when the component goes idle, and `wm8711_set_bias_level()` syncs cache on resume and powers down fully on OFF.
- Dependencies: ALSA SoC/DAPM, regmap 7-bit/9-bit, optional I2C/SPI transport, DT compatible `"wlf,wm8711"`, register constants from `wm8711.h`.
- Risks/study notes: `get_coeff()` returns `0` on no match, so unsupported MCLK/rate combinations silently fall back to the first table entry; `set_dai_sysclk()` only accepts a fixed whitelist of crystal rates.

## `sources/bpf-next/sound/soc/codecs/wm8711.h`
- Purpose: WM8711 register-address and basic constant header.
- Important symbols: addresses for output volume, analog/digital control, power, interface, sample-rate, active, and reset registers; `WM8711_SYSCLK` and `WM8711_DAI`.
- Integration role: Supports `wm8711.c` register access and machine-driver clock selection.
- Risks/study notes: Sparse header with no field masks, so implementation uses raw bit manipulation throughout.

## `sources/bpf-next/sound/soc/codecs/wm8727.c`
- Purpose: Extremely small platform codec driver for WM8727, representing a fixed-function DAC with no configuration bus.
- Important symbols: one playback DAI (`"wm8727-hifi"`), `WM8727_RATES`, and a trivial DAPM graph from `"Playback"` to `VOUTL/VOUTR`.
- Integration role: Registers a component/DAI on probe; all rate selection is assumed to be automatic in hardware from MCLK/BCLK ratios.
- Dependencies: platform bus and ALSA SoC only; no regmap, no controls, no bias management.
- Risks/study notes: No format callbacks or validation beyond static rate/format masks, so machine drivers must match the part’s implicit hardware requirements.

## `sources/bpf-next/sound/soc/codecs/wm8728.c`
- Purpose: Playback-only ASoC DAC driver for WM8728 with cached regmap, simple digital volume/deemphasis controls, and slave I2S configuration.
- Important symbols: `wm8728_reg_defaults`, `wm8728_snd_controls`, DAPM DAC/output widgets, and DAI ops `hw_params`, `mute_stream`, `set_fmt`.
- Data/power path: `wm8728_hw_params()` programs word length into `WM8728_DACCTL`; `wm8728_set_dai_fmt()` allows only slave I2S with selectable clock polarity; `wm8728_set_bias_level()` explicitly clears/sets powerdown bit and syncs cache on OFF->STANDBY.
- Dependencies: regmap over I2C or SPI, ALSA SoC/DAPM, DT compatible `"wlf,wm8728"`, macros from `wm8728.h`.
- Risks/study notes: No explicit `volatile_reg` callback despite unreadable register space comment; driver deliberately supports only a subset of hardware interface modes.

## `sources/bpf-next/sound/soc/codecs/wm8728.h`
- Purpose: Minimal WM8728 register-address header.
- Important symbols: `WM8728_DACLVOL`, `WM8728_DACRVOL`, `WM8728_DACCTL`, `WM8728_IFCTL`.
- Integration role: Used by `wm8728.c` for all register access.
- Risks/study notes: No field masks, so register programming in the implementation is literal-bit based.

## `sources/bpf-next/sound/soc/codecs/wm8731-i2c.c`
- Purpose: I2C transport shim for the shared WM8731 codec core.
- Important symbols: `wm8731_i2c_probe()` allocates `wm8731_priv`, creates an I2C regmap from exported `wm8731_regmap`, and calls shared `wm8731_init()`.
- Integration role: Binds DT/I2C IDs to the common codec logic in `wm8731.c`; isolates bus-specific setup from the main driver.
- Dependencies: `wm8731.h`, devm regmap, I2C core, OF compatible `"wlf,wm8731"`.
- Risks/study notes: All functional behavior lives in `wm8731.c`; this file is only transport glue.

## `sources/bpf-next/sound/soc/codecs/wm8731-spi.c`
- Purpose: SPI transport shim for the shared WM8731 codec core.
- Important symbols: `wm8731_spi_probe()` mirrors the I2C path with `devm_regmap_init_spi()` and shared `wm8731_init()`.
- Integration role: Registers a `module_spi_driver()` instance for `"wm8731"` while reusing the common component/DAI implementation.
- Dependencies: SPI core, exported `wm8731_regmap` and `wm8731_init()`, OF compatible `"wlf,wm8731"`.
- Risks/study notes: Same split-driver pattern as the I2C file; useful when tracing how bus-specific state reaches the shared core.

## `sources/bpf-next/sound/soc/codecs/wm8731.c`
- Purpose: Shared WM8731 codec core implementing controls, DAPM, power/regulator/clock handling, rate constraints, deemphasis policy, and DAI ops.
- Important symbols: `wm8731_priv` state from `wm8731.h`; `wm8731_set_deemph()` and bool-ext control keep deemphasis aligned with actual playback rate; `wm8731_init()` performs one-time regulator/reset/register setup before component registration.
- Clocking/rates: `coeff_div[]` encodes valid MCLK/rate combinations; `wm8731_set_dai_sysclk()` selects constraint tables based on MCLK and optionally programs an external `mclk`; `startup()` applies runtime rate constraints.
- Power/integration: Supplies `"AVDD"`, `"HPVDD"`, `"DCVDD"`, `"DBVDD"` are bulk-managed; bias transitions enable regulators, sync regcache, gate/ungate `mclk`, and power down with `regcache_mark_dirty()`. DAPM includes OSC and ACTIVE supplies plus input mux/output mixer topology.
- Dependencies: shared by both bus front-ends, exported `wm8731_regmap`/`wm8731_init`, Linux clk and regulator APIs, ALSA SoC/DAPM/TLV.
- Risks/study notes: `get_coeff()` returns `0` on no match, so bad MCLK/rate pairs degrade silently unless blocked earlier by constraints; deemphasis updates are mutex-protected and depend on `playback_fs`, so order of sysclk/hw_params/control writes matters.

## `sources/bpf-next/sound/soc/codecs/wm8731.h`
- Purpose: Shared WM8731 private/public header for the transport shims and core driver.
- Important symbols: register addresses, sysclk source IDs (`WM8731_SYSCLK_MCLK`, `WM8731_SYSCLK_XTAL`), `WM8731_NUM_SUPPLIES`, `struct wm8731_priv`, exported `wm8731_regmap`, and `wm8731_init()`.
- Integration role: Defines the shared state layout used across I2C/SPI probe files and the common implementation.
- Dependencies: includes mutex/regmap/regulator types and forward-declares `struct clk` plus ALSA rate-constraint type.
- Risks/study notes: This header exposes internal driver state, so transport files are tightly coupled to the common core.

## `sources/bpf-next/sound/soc/codecs/wm8737.c`
- Purpose: Capture-focused ASoC driver for WM8737 with regulators, rich PGA/ALC/noise-gate/3D controls, flexible input routing, and both I2C/SPI support.
- Important symbols: `wm8737_priv` stores regmap, supplies, and selected `mclk`; `coeff_div[]` maps MCLK/rate to `CLOCKING` bits; DAPM models input selectors, preamp bypass paths, PGAs, ADCs, and AIF output.
- Clocking/data path: `wm8737_set_dai_sysclk()` validates MCLK against the coefficient table; `wm8737_hw_params()` chooses clocking/USB/CLKDIV2 and word length; `wm8737_set_dai_fmt()` configures master/slave, format, and only normal or NB_IF polarity cases.
- Power/integration: `wm8737_set_bias_level()` stages VMID/VREF with regulator enable, regcache sync, and long bias ramp; `probe()` temporarily enables supplies, resets, latches PGA update bits, then forces STANDBY bias.
- Dependencies: regmap, bulk regulators `"DCVDD"`, `"DBVDD"`, `"AVDD"`, `"MVDD"`, ALSA SoC/DAPM, field macros from `wm8737.h`.
- Risks/study notes: DAI name is just `"wm8737"` rather than the common `-hifi` style; `rbypass_mux` is labeled `"Left Bypass"` in code, which looks like a copy/paste UI naming bug.

## `sources/bpf-next/sound/soc/codecs/wm8737.h`
- Purpose: Full register/bitfield header for WM8737.
- Important symbols: complete register set through `WM8737_RESET` plus masks/shifts for PGA, path select, ADC, bias, clocking, mic preamp, ALC, and noise-gate fields.
- Integration role: Strongly typed bit definitions consumed heavily by `wm8737.c` `update_bits()` calls and control declarations.
- Risks/study notes: Header comment incorrectly says “WM8523 ALSA SoC Audio driver”; otherwise it is the main authoritative field map for this codec.

## `sources/bpf-next/sound/soc/codecs/wm8741.c`
- Purpose: Stereo DAC driver for WM8741 with optional mono/differential output modes, regulator-managed power, dynamic sample-rate constraints from sysclk, and I2C/SPI support.
- Important symbols: `wm8741_priv` carries platform data, sysclk, and active constraint table; `wm8741_configure()` applies differential mode and latches volume-update bits; `wm8741_add_controls()` selects stereo or mono-left/right control sets based on mode.
- Clocking/data path: `wm8741_set_dai_sysclk()` maps allowed MCLKs to prebuilt rate-constraint lists; `startup()` applies constraints; `hw_params()` validates LRCLK against the active constraint list, sets word length, and selects oversampling range.
- Power/integration: probe enables `"AVDD"`/`"DVDD"`, resets, configures the codec, and registers variant-specific controls; suspend/resume is regcache-based.
- Dependencies: regmap over I2C/SPI, OF/property `diff-mode` or platform data, regulators, ALSA SoC/TLV, `wm8741.h`.
- Risks/study notes: No explicit bias callback, so supply enable/disable is only probe/remove scoped in visible code; unsupported `diff-mode` values fail probe.

## `sources/bpf-next/sound/soc/codecs/wm8741.h`
- Purpose: WM8741 register and field definition header plus small platform-data ABI.
- Important symbols: attenuation/format/mode register addresses, field masks for format, oversampling, differential mode, and update bits; `WM8741_DIFF_MODE_*` values; `struct wm8741_platform_data`.
- Integration role: Consumed by `wm8741.c` for control selection, sample-width/format programming, and DT/platform-data configuration.
- Risks/study notes: Header comment says “WM8423” instead of `WM8741`, a visible typo.

## `sources/bpf-next/sound/soc/codecs/wm8750.c`
- Purpose: Feature-rich stereo codec driver for WM8750/WM8987 with playback/capture mixers, many user controls, DAPM routing, MCLK/rate tables, and I2C/SPI support.
- Important symbols: large control enum table, DAPM graph covering line muxes/PGAs/ADC/DAC/mono/out3 paths, `coeff_div[]` for sample-rate programming, and DAI ops for hw_params, mute, format, and sysclk.
- Clocking/data path: `wm8750_set_dai_sysclk()` whitelists MCLKs; `wm8750_pcm_hw_params()` sets word length and sample-rate bits from `coeff_div`; `wm8750_set_dai_fmt()` programs master/slave, protocol, and inversion.
- Power/integration: `wm8750_set_bias_level()` handles VMID ramp and cache sync on OFF->STANDBY; probe resets the codec and latches multiple update bits. One DAI supports symmetric playback/capture capabilities.
- Dependencies: ALSA SoC/DAPM, regmap over I2C/SPI, OF compatibles `"wlf,wm8750"` and `"wlf,wm8987"`, register macros from `wm8750.h`.
- Risks/study notes: Probe functions create a regmap but do not store it in `wm8750_priv`; the driver appears to rely on device-associated regmap lookup via the component layer. `get_coeff()` returns `-EINVAL` and logs on unsupported combinations, which is safer than older siblings.

## `sources/bpf-next/sound/soc/codecs/wm8750.h`
- Purpose: WM8750 register-address header with a few top-level constants.
- Important symbols: addresses for input/output volume, ADC/DAC, tone, ALC, routing, power, and mono/output-mixer registers; `WM8750_SYSCLK`.
- Integration role: Central register index source for the large control/DAPM implementation in `wm8750.c`.
- Risks/study notes: No field masks, so the `.c` file is full of literal bit operations and enum offsets.

## `sources/bpf-next/sound/soc/codecs/wm8753.c`
- Purpose: Complex dual-DAI WM8753 driver supporting separate HiFi and Voice paths, fast DAI-mode switching, PLL programming, extensive analog routing, and both I2C/SPI transports.
- Important symbols: `wm8753_priv` tracks `sysclk`, `pcmclk`, cached hi-fi/voice format selections, active DAI mode, and delayed cap-charge work; controls include `DAI Mode` via custom get/set handlers, many mixer/ALC/tone/route settings, and a very large DAPM graph.
- Clocking/data path: two families of format/hw_params functions (`wm8753_i2s_*` for HiFi, `wm8753_pcm_*` for Voice); `wm8753_set_dai_pll()` programs PLL1/PLL2; `wm8753_set_dai_sysclk()` distinguishes `WM8753_MCLK` vs `WM8753_PCMCLK`; mode-specific helpers rewire clock sources and interface formatting.
- Integration role: exports two DAIs (`"wm8753-hifi"` and `"wm8753-voice"`); `wm8753_set_dai()` forbids mode changes while active and reapplies stored formats after switching mode bits in `WM8753_IOCTL`.
- Power management: delayed `charge_work` models cap-charge/VMID ramp; bias transitions switch between 5k/50k/500k VMID behavior and cancel/flush scheduled work as needed; resume is regcache-based.
- Dependencies: regmap over I2C/SPI, ALSA SoC/DAPM/TLV, OF compatible `"wlf,wm8753"`, many register and constant definitions from `wm8753.h` not shown here.
- Risks/study notes: This is the densest file in the subset and worth studying by subsystem: DAI-mode switching, PLL math, and DAPM routing are largely independent concerns. Several helpers use raw masks and duplicated protocol logic, so regressions are easy when changing one mode path without the others.
