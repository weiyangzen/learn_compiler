## `sources/bpf-next/sound/soc/codecs/wm8753.h`
- Pure hardware-definition header for the WM8753 codec: register addresses, PLL IDs, clock-source IDs, divider IDs, and pre-shifted divider encodings.
- Important symbols are the register map (`WM8753_DAC` through `WM8753_ADCTL2`) and the clock/divider constants such as `WM8753_PCM_DIV_*`, `WM8753_BCLK_DIV_*`, and `WM8753_VXCLK_DIV_*`.
- Integration role is low-level ABI glue for a codec driver elsewhere: callers write these constants directly into register fields, so the numeric values are part of the hardware programming contract.
- Dependencies are only the C preprocessor; there is no code, validation, or type safety in this file.
- Risks: values are raw shifted bit patterns rather than masks plus values, so combining them incorrectly can silently corrupt unrelated fields; there are no helper macros documenting which register each encoding belongs to.
- Study note: separate “which register” constants from “which logical divider selector” constants and from “encoded field values”; they live at different abstraction levels.

## `sources/bpf-next/sound/soc/codecs/wm8770.c`
- Full ASoC codec driver for WM8770 over SPI, with regmap-backed register caching, regulator management, ALSA controls, DAPM graph, and one symmetric playback/capture DAI.
- Core state lives in `struct wm8770_priv` (`regmap`, three supplies, regulator notifiers, cached `sysclk`, component pointer). Register defaults and `wm8770_regmap` define a 7-bit register / 9-bit value bus format with `REGCACHE_MAPLE`.
- Important control/data-path code:
  - `wm8770_set_fmt()` programs serial format, polarity, and master/slave mode into `WM8770_IFACECTRL` and `WM8770_MSTRCTRL`.
  - `wm8770_hw_params()` selects sample width and, in master mode, derives MCLK/LRCLK ratios from the fixed `mclk_ratios[]` table using stored `sysclk`.
  - `wm8770_set_bias_level()` powers regulators on/off and syncs the regcache when leaving `BIAS_OFF`.
  - `vout12supply_event()` / `vout34supply_event()` gate output-supply bits through DAPM events.
- Integration role: registers `wm8770-hifi`, exposes mixer/volume/mux controls, binds to OF `wlf,wm8770`, and relies on machine drivers to provide clocking via `.set_sysclk()` and DAI format selection.
- Dependencies: SPI, regmap, bulk regulators, ALSA SoC core, DAPM, OF device matching.
- Risks: `sysclk` is only stored, not validated at set time; supported master ratios are limited to six hardcoded values; notifier registration failures are logged but do not abort probe, which weakens cache-dirty handling after regulator disable events.
- Study note: the driver splits “transport/power bring-up” (`wm8770_spi_probe`, regulator notifiers) from “audio interface programming” (`set_fmt`, `hw_params`) cleanly; read those paths separately.

## `sources/bpf-next/sound/soc/codecs/wm8770.h`
- Register-definition header for WM8770 plus two small driver-facing constants (`WM8770_RESET`, `WM8770_CACHEREGNUM`).
- Important symbols are the sequential register IDs for output volumes, DAC/ADC control, interface control, muxes, powerdown, and reset.
- Integration role: `wm8770.c` uses these numeric IDs for reg defaults, controls, DAPM, and bus transactions; the values are the hardware-facing register ABI.
- Dependencies are minimal; this file is consumed by C code but has no logic of its own.
- Risks: constants are raw numbers without field masks; `WM8770_CACHEREGNUM` is present but the visible driver instead uses `WM8770_RESET` as `max_register`, so this macro looks legacy/non-authoritative in the visible subset.
- Study note: pair this header with `wm8770_reg_defaults[]` in the C file to see which registers are actually expected to exist and have cached defaults.

## `sources/bpf-next/sound/soc/codecs/wm8776.c`
- ASoC driver for WM8776/WM8775 with shared core logic and both SPI and I2C transport front ends.
- Core state is `struct wm8776_priv` with `regmap` and per-DAI `sysclk[2]`. The code exposes two DAIs: `WM8776_DAI_DAC` and `WM8776_DAI_ADC`, each with its own ops table.
- Important implementation points:
  - `wm8776_set_fmt()` chooses register/bit conventions based on DAI ID, then programs format, inversion, and master/slave state.
  - `wm8776_hw_params()` sets word length and, if that DAI is master, searches the fixed `mclk_ratios[]` table using the DAI-specific `sysclk`.
  - `wm8776_set_bias_level()` only manipulates chip powerdown state and regcache sync; there is no explicit external regulator handling in this file.
  - `wm8776_probe()` resets the codec and latches update bits for headphone/DAC right-channel volume registers.
- Integration role: shared codec component registered from either `wm8776_spi_probe()` or `wm8776_i2c_probe()`, matched via OF `wlf,wm8776` and I2C IDs `wm8775`/`wm8776`.
- Dependencies: regmap, ALSA SoC, SPI/I2C core, DAPM. Chip-type selection from `wm8776_i2c_id[]` is visible but not used to vary runtime behavior here.
- Risks: WM8775 and WM8776 share one implementation with no visible feature differentiation; module init manually registers I2C then SPI and can leave one bus driver registered if the second registration fails.
- Study note: the DAI-ID split is the key design choice here; most “duplicate-looking” logic exists because DAC and ADC have separate interface registers and master bits.

## `sources/bpf-next/sound/soc/codecs/wm8776.h`
- Compact hardware-definition header for WM8776: register addresses, `WM8776_DAI_DAC` / `WM8776_DAI_ADC`, and `WM8776_CACHEREGNUM`.
- Important symbols cover headphone, DAC, ADC, ALC/noise-gate, mux, powerdown, and reset registers.
- Integration role: the C driver uses these numbers directly for controls, DAPM widgets/routes, regcache defaults, and DAI register selection.
- Risks: as with similar codec headers, the values are raw register IDs only; callers must know field positions from the C code or datasheet.
- Study note: the DAI ID constants are operational API for the driver logic, not hardware registers; keep them distinct from the register-address block.

## `sources/bpf-next/sound/soc/codecs/wm8782.c`
- Simple platform-driver ASoC codec for WM8782, a strap-pin-configured stereo ADC with no visible regmap/register programming path.
- Private state is minimal: `struct wm8782_priv` stores two regulators and `max_rate`. `wm8782_dai_startup()` enforces an 8kHz-to-`max_rate` runtime constraint.
- Important configuration comes from DT property `wlf,fsampen`, mapped in `wm8782_probe()` to `max_rate` values `48000`, `96000`, or `192000`; default is `0` to avoid overclocking.
- Integration role: registers one capture-only DAI named `wm8782`, exposes only two DAPM input pins (`AINL`, `AINR`), and powers supplies in component probe/remove/suspend/resume.
- Dependencies: platform bus, regulators, OF matching, ALSA SoC. No SPI/I2C/regmap dependency is visible.
- Risks: capability is entirely determined by board strapping plus `wlf,fsampen`; invalid property values hard-fail probe, and there is no runtime reconfiguration path.
- Study note: this is mostly a policy wrapper around supplies and PCM constraints, unlike the larger WM87xx/WM89xx drivers that actively program many registers.

## `sources/bpf-next/sound/soc/codecs/wm8804-i2c.c`
- Thin I2C transport wrapper around the shared WM8804 core.
- `wm8804_i2c_probe()` creates an I2C regmap with `wm8804_regmap_config` and then delegates all real initialization to `wm8804_probe()`. `wm8804_i2c_remove()` delegates teardown to `wm8804_remove()`.
- Integration role: provides bus binding, IDs, and power-management hookup (`pm_ptr(&wm8804_pm)`), with OF, ACPI, and legacy I2C ID tables.
- Dependencies: I2C core, ACPI/OF matching, regmap, and the exported symbols from `wm8804.c`.
- Risks: transport file has almost no policy of its own, so any behavioral issue is likely in shared core or regmap configuration; probe success depends entirely on the core’s device-ID and power sequencing.
- Study note: read this only after `wm8804.c`; by itself it is just adapter glue.

## `sources/bpf-next/sound/soc/codecs/wm8804-spi.c`
- SPI transport wrapper for the shared WM8804 core, parallel to the I2C variant.
- `wm8804_spi_probe()` builds an SPI regmap using `wm8804_regmap_config`, then calls `wm8804_probe()`. Remove path calls `wm8804_remove()`.
- Integration role: registers the SPI driver, OF-compatible `wlf,wm8804`, and runtime PM hooks through exported `wm8804_pm`.
- Dependencies: SPI core, regmap, shared WM8804 core API.
- Risks: same shared-core dependency as the I2C file; unlike the I2C wrapper, there is no ACPI or legacy ID table here.
- Study note: useful mainly for understanding transport split and why `wm8804.c` exports both probe/remove and regmap config.

## `sources/bpf-next/sound/soc/codecs/wm8804.c`
- Shared ASoC core for the WM8804 S/PDIF transceiver: DAPM graph, DAI ops, PLL calculation, runtime PM, regulator/reset handling, and exported probe/remove/regmap symbols for transport wrappers.
- Core state in `struct wm8804_priv` includes `regmap`, two supplies plus regulator-disable notifiers, optional reset GPIO, `mclk_div`, and `aif_pwr` refcount for coordinated AIF power gating.
- Important implementation areas:
  - DAPM models `SPDIFRX`, `SPDIFTX`, AIF in/out, and a `Tx Source` mux. `txsrc_put()` temporarily powers down transmitter while changing source.
  - `wm8804_set_fmt()` and `wm8804_hw_params()` program shared TX/RX serial format and 16/20/24-bit word length.
  - `pll_factors()` computes prescale/N/K plus post-divider mode, targeting a 90–100MHz PLL operating region from `post_table[]`.
  - `wm8804_set_pll()` uses runtime PM around PLL power changes and writes PLL1-5 fields.
  - `wm8804_probe()` enables supplies, handles optional reset GPIO vs soft reset, verifies device ID `0x8805`, registers the component, and enables runtime PM.
- Integration role: bus-independent core used by both I2C and SPI front ends; exports `wm8804_regmap_config`, `wm8804_probe()`, `wm8804_remove()`, and `wm8804_pm`.
- Dependencies: regmap, bulk regulators, GPIO descriptors, runtime PM, ALSA SoC/DAPM.
- Risks: supported PCM word lengths stop at 24-bit; PLL setup only succeeds for combinations representable by `post_table[]` and N in `[5,13]`; `mclk_div` must be configured correctly before PLL setup for some frequencies.
- Study note: the driver is structured around hardware clock ownership. Follow `set_clkdiv`/`set_sysclk`/`set_pll` together rather than in isolation.

## `sources/bpf-next/sound/soc/codecs/wm8804.h`
- Public hardware/API header for the WM8804 core and its transport wrappers.
- Important symbols:
  - Register map constants from `WM8804_RST_DEVID1` through `WM8804_PWRDN`.
  - Driver API/ABI constants for clock sources and divider selectors (`WM8804_TX_CLKSRC_*`, `WM8804_CLKOUT_SRC_*`, `WM8804_CLKOUT_DIV`, `WM8804_MCLK_DIV`, `WM8804_MCLKDIV_*`).
  - Exported declarations for `wm8804_regmap_config`, `wm8804_pm`, `wm8804_probe()`, and `wm8804_remove()`.
- Integration role: shared contract between `wm8804.c` and the I2C/SPI wrappers; machine drivers also use the clock/divider IDs with DAI ops.
- Risks: the clock/divider constants are semantic API values interpreted by driver switch statements, not direct frequencies; passing the wrong ID silently targets the wrong register field.
- Study note: this header mixes hardware register numbers and driver control IDs, so keep those categories separate when tracing call sites.

## `sources/bpf-next/sound/soc/codecs/wm8900.c`
- Large ASoC codec driver for WM8900 with custom register definitions in-file, regmap caching, complex DAPM topology, FLL programming, and both SPI/I2C transports.
- Important state and configuration:
  - `struct wm8900_priv` stores `regmap` plus cached `fll_in`/`fll_out`.
  - `wm8900_reg_defaults[]` seeds a wide 16-bit register cache; `wm8900_regmap` uses 8-bit register addresses and 16-bit values.
  - `wm8900_hp_event()` performs staged headphone clamp/short/output sequencing with long sleeps to avoid pops.
  - `fll_factors()` / `wm8900_set_fll()` compute and program FLL ratio/divider/N/K and cache active FLL settings.
- Audio-interface logic:
  - `wm8900_hw_params()` sets word length and enables the DAC sloping stopband filter at low playback rates.
  - `wm8900_set_dai_fmt()` handles master/slave, DSP/I2S/left/right-justified formats, and clock inversion.
  - `wm8900_set_dai_clkdiv()` exposes raw divider programming for BCLK, OPCLK, DAC/ADC LRCLK, DAC/ADC clock dividers, and LRCLK mode.
  - `wm8900_mute()` toggles `WM8900_REG_DACCTRL_MUTE`.
- Integration role: registers one `wm8900-hifi` DAI, large control surface, and DAPM graph spanning inputs, DAC/ADC, mixers, lineouts, and headphone amplifier. Probe validates chip ID `0x8900`, enters standby bias, latches volume-update bits, and sets output-bias control.
- Dependencies: ALSA SoC, regmap, SPI/I2C, DAPM. No OF matching is visible; transport registration is manual in `module_init`.
- Risks: TODOs are explicit in source (tristate, TDM, jack detect, FLL source selection only from MCLK); manual dual-bus module init can partially succeed; I2C remove is empty; several power transitions rely on `schedule_timeout_interruptible()`/`msleep()` timing.
- Study note: this file interleaves hardware bring-up policy and user-visible mixer graph. Follow the bias/FLL path separately from the DAPM/control declarations.

## `sources/bpf-next/sound/soc/codecs/wm8900.h`
- Small public header exposing driver-facing divider/FLL constants for WM8900.
- Important symbols are `WM8900_FLL`, the divider selector IDs (`WM8900_BCLK_DIV` through `WM8900_LRCLK_MODE`), and the raw encoded divider values for BCLK/ADC/DAC clocks.
- Integration role: machine drivers pass these IDs and encodings into `.set_pll()` / `.set_clkdiv()` implemented in `wm8900.c`.
- Risks: these are pre-encoded register field values, not human-readable divisors; using the wrong constant writes a valid but unintended bit pattern.
- Study note: unlike later codecs here, most register definitions live in the `.c` file, so this header is only the machine-driver control surface.

## `sources/bpf-next/sound/soc/codecs/wm8903.c`
- Feature-rich I2C-only ASoC codec driver for WM8903, including regulators, regmap caching, DAPM sequencing, DC-servo orchestration, class-W power optimization, optional GPIO exposure, and microphone jack detection via IRQ.
- Core state in `struct wm8903_priv` is extensive: platform data, `regmap`, four supplies, cached `sysclk`, locking for deemphasis state, DC-servo pending/cache arrays, `class_w_users`, jack-detect state, and optional `gpio_chip`.
- Key implementation pieces:
  - Register access policy is explicit via `wm8903_readable_register()` and `wm8903_volatile_register()`.
  - `wm8903_dcs_event()` plus `wm8903_seq_notifier()` coordinate delayed DC-servo startup, optionally restoring cached offsets instead of recalibrating.
  - `wm8903_class_w_put()` wraps DAPM bypass switches so enabling analogue bypass disables dynamic charge-pump/Class-W optimization until the bypass is removed.
  - `wm8903_hw_params()` approximates clock/sample-rate setup from `clk_sys_ratios[]`, `bclk_divs[]`, and `sample_rates[]`, then applies deemphasis selection through `wm8903_set_deemph()`.
  - `wm8903_mic_detect()` and `wm8903_irq()` implement mic present/short reporting with polarity flipping after each interrupt.
- Integration role: registers one `wm8903-hifi` DAI with symmetric-rate playback/capture, very large ALSA control surface, and a deep DAPM graph covering analogue inputs, DMIC/ADC, playback/capture muxing, sidetone, headphone/line/speaker outputs, charge pump, and DC servo.
- Dependencies: I2C, regmap, bulk regulators, IRQ core, optional GPIOLIB, ALSA jack reporting, OF/platform data. Probe can synthesize platform data from IRQ trigger type and DT properties.
- Risks: clocking is approximate rather than exact; mic-detect IRQs can be lost before machine-driver configuration, which the source explicitly warns about; startup/shutdown contain many fixed sleeps; GPIO DT values use special sentinel translation rules (`0`, `0xffffffff`, `>0x7fff`) that are easy to misuse.
- Study note: the most valuable reading order is probe/setup, then bias/DC-servo sequencing, then `hw_params()`, then jack/GPIO support. The control and route tables are large but mostly declarative.

## `sources/bpf-next/sound/soc/codecs/wm8903.h`
- Hardware-definition and exported-API header for WM8903. It declares `wm8903_mic_detect()` and provides the register/bitfield vocabulary consumed heavily by `wm8903.c`.
- Important content:
  - Register addresses from `WM8903_SW_RESET_AND_ID` through `WM8903_ANALOGUE_OUTPUT_BIAS_0`.
  - Bitfield masks/shifts/widths for power, clocking, AIF format, digital volumes, DRC, analogue routing, charge pump, class W, write sequencer, GPIO/interrupts, and DC-servo control.
  - Helper symbolic values such as `WM8903_VMID_RES_*`.
- Integration role: this is effectively the hardware programming ABI for the driver; nearly every register operation in `wm8903.c` is expressed through these macros.
- Dependencies: includes `<linux/i2c.h>` and assumes the ASoC component/jack types used by the exported mic-detect function. Platform-data structures referenced by the C file come from a separate public header (`<sound/wm8903.h>`), not from this file.
- Risks: very large macro surface with raw masks/shifts invites misuse if callers do not pair the right mask/value/shift; several logical domains share similar naming, so mis-targeting adjacent analogue or interrupt fields is easy.
- Study note: treat this as a reference manual, not narrative code. Use it while reading the C file’s register writes and DAPM event handlers.
