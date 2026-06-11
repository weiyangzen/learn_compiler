## `sources/bpf-next/sound/soc/codecs/cs42l52.c`
- Purpose: ASoC I2C codec driver for the Cirrus CS42L52. It defines regmap defaults, ALSA mixer controls, DAPM graph, clock selection, DAI ops, beep/input integration, and the device probe path.
- Important symbols: `struct cs42l52_private`, `clk_map_table`, `cs42l52_ops`, `cs42l52_dai`, `soc_component_dev_cs42l52`, `cs42l52_regmap`, `cs42l52_threshold_patch`. DT/platform knobs handled in probe are `cirrus,mica-differential-cfg`, `cirrus,micb-differential-cfg`, `cirrus,micbias-lvl`, `cirrus,chgfreq-divisor`, and optional `cirrus,reset` GPIO.
- Dependencies: Linux ASoC core, DAPM, regmap, I2C, GPIO descriptor API, input subsystem for beep injection, and register/bit definitions from `cs42l52.h`.
- Integration role: This is the behavior-bearing implementation for the codec. Machine drivers call the DAI ops (`set_sysclk`, `set_fmt`, `hw_params`, `mute_stream`), while userspace sees the control set and DAPM routing it exports.
- Risks: `CS42L52_BEEP_RATE_MASK` from the header is used with a shifted value in `cs42l52_beep_work()`, but the mask is low-nibble sized; that looks inconsistent with `best << CS42L52_BEEP_RATE_SHIFT`. `cs42l52_probe()` initializes `config.format` with `CS42L52_DEFAULT_FORMAT`, which is a PCM format bitmask, not an interface-control register image. The DAPM route table has duplicated `"Capture" <- "AIFOUTL"` entries, so `"AIFOUTR"` may be missing. Clock inversion handling in `cs42l52_set_fmt()` effectively ignores frame inversion distinctions.
- Study notes: Good file for tracing classic ASoC codec structure: register defaults, user controls, DAPM widgets/routes, clock table lookup, bias transitions, then bus-level probe. The beep path is also a useful example of bridging ALSA codec state with the Linux input layer and a sysfs attribute.

## `sources/bpf-next/sound/soc/codecs/cs42l52.h`
- Purpose: Register map and bitfield header for CS42L52, plus driver-facing constants such as default clock, supported MCLK range, and helper masks/shifts.
- Important symbols: register addresses like `CS42L52_PWRCTL1`, `CS42L52_CLK_CTL`, `CS42L52_IFACE_CTL1`, `CS42L52_BEEP_*`; mode bits such as `CLK_*`, `CS42L52_IFACE_CTL1_*`, and powerdown masks; identity constants `CS42L52_CHIP_ID` and `CS42L52_MAX_REGISTER`.
- Dependencies: Included by the C driver and expected to align exactly with device register layout and ALSA control programming.
- Integration role: Central ABI for the driver implementation. All regmap operations, control definitions, DAPM bindings, and clock/beep configuration use these constants.
- Risks: There are naming/quality issues that matter when reading code: `CS42L52_CHIP_SWICTH` is misspelled, and `CS42L52_DEFAULT_FORMAT` is an ALSA PCM format bit rather than a hardware register value, which makes its use in the `.c` file easy to misuse. `CS42L52_BEEP_RATE_MASK` is defined as `0x0F` despite `CS42L52_BEEP_RATE_SHIFT` being `4`, which looks suspicious against the implementation.
- Study notes: This file is the fastest way to decode the control and DAPM sections in `cs42l52.c`. The clock and interface macros explain how the packed `CLK_CTL` and `IFACE_CTL1` values are assembled.

## `sources/bpf-next/sound/soc/codecs/cs42l56.c`
- Purpose: ASoC codec driver for CS42L56. It manages supplies, regmap state, DAI format/clocking, ALSA controls, DAPM routing, beep support, and OF-configured analog options.
- Important symbols: `struct cs42l56_private`, `cs42l56_supply_names`, `clk_ratio_table`, `cs42l56_ops`, `cs42l56_dai`, `soc_component_dev_cs42l56`, `cs42l56_regmap`, `cs42l56_handle_of_data()`. OF properties include `cirrus,ain1a-reference-cfg`, `cirrus,ain2a-reference-cfg`, `cirrus,ain1b-reference-cfg`, `cirrus,ain2b-reference-cfg`, `cirrus,micbias-lvl`, `cirrus,chgfreq-divisor`, `cirrus,adaptive-pwr-cfg`, and HPF frequency properties.
- Dependencies: ASoC core/DAPM, regulator bulk API, regmap, I2C, GPIO descriptors, OF parsing, and `cs42l56.h`.
- Integration role: Full codec implementation for the CS42L56 family. The I2C probe enables supplies, verifies chip ID, applies platform/DT configuration, then registers the component and its single DAI.
- Risks: `cs42l56_handle_of_data()` reads `"cirrus,hpf-left-freq"` twice, storing the second read into `hpfb_freq`; that strongly suggests the right-channel property name is wrong in code. `struct cs42l56_private` puts beep fields under `#if IS_ENABLED(CONFIG_INPUT)`, but the beep helper functions are unconditional in this file, which is a compile/configuration hazard. In `cs42l56_set_bias_level()`, regcache sync happens before regulators are enabled on OFF->STANDBY transition, which is an unusual ordering.
- Study notes: Compared with CS42L52, this driver shows a clearer supply-managed lifecycle and more explicit split between clock prediv/div2 setup and sample-rate ratio programming. The DAPM graph also exposes more selectable output-source paths.

## `sources/bpf-next/sound/soc/codecs/cs42l56.h`
- Purpose: Register and bitfield definitions for the CS42L56 codec, including supported MCLK constants and encoded LRCLK ratios.
- Important symbols: register IDs from `CS42L56_CHIP_ID_1` through `CS42L56_LIM_ATTACK_RATE`, clock-control bits like `CS42L56_MASTER_MODE`, `CS42L56_MCLK_PREDIV`, `CS42L56_CLK_RATIO_MASK`, path-control masks, beep masks, and supported frequencies such as `CS42L56_MCLK_12MHZ`.
- Dependencies: Consumed directly by `cs42l56.c` for regmap operations and ALSA control definitions.
- Integration role: Hardware description layer for the driver. It is especially important for the clock table in the `.c` file, since the table values are encoded entirely in terms of these macros.
- Risks: Header quality is uneven: the file banner says `cs42l52.h` instead of `cs42l56.h`, which is harmless at runtime but a warning sign while auditing. Some masks encode combined semantics tightly, so incorrect use of raw values in the `.c` file would be hard to spot without cross-checking here.
- Study notes: The LRCLK ratio constants are the key to understanding `cs42l56_get_mclk_ratio()` and why the driver only accepts a fixed set of MCLK/sample-rate combinations.

## `sources/bpf-next/sound/soc/codecs/cs42l73.c`
- Purpose: Large multi-interface ASoC codec driver for CS42L73, covering three DAIs (`XSP`, `ASP`, `VSP`), mixed analog/digital input paths, output mixers, ASRC-related rate bookkeeping, and I2C probe/reset.
- Important symbols: `struct cs42l73_private`, `config[3]`, `cs42l73_mclk_coeffs`, `cs42l73_mclkx_coeffs`, `cs42l73_ops`, `cs42l73_dai[]`, `soc_component_dev_cs42l73`, and `cs42l73_regmap`. Probe-time DT input is minimal here: only `chgfreq` plus optional `reset` GPIO are parsed.
- Dependencies: ASoC/DAPM, regmap, I2C, GPIO descriptors, and `cirrus_read_device_id()` from `cirrus_legacy.h`. Register layout and helpers come from `cs42l73.h`.
- Integration role: This is the main functional driver for a more complex codec with multiple serial ports and internal mixers. Machine drivers can independently configure each DAI, while the codec maintains per-port format/rate state in `config[]`.
- Risks: `cs42l73_set_sysclk()` calls `cs42l73_set_mclk()` before updating `priv->mclksel`, but `cs42l73_set_mclk()` programs `CS42L73_DMMCC` using the current `mclksel`; clock-source changes therefore appear to program hardware using the old selection. Power-state handling is asymmetric: `SND_SOC_BIAS_OFF` powers down and disables MCLK but does not switch regcache into cache-only mode. DT property names are inconsistent with nearby Cirrus drivers (`"chgfreq"` and `"reset"` instead of namespaced keys).
- Study notes: This file is the richest example in the set for studying ASoC mixer topology. The DAPM graph exposes several loopback-style internal routes, and the per-DAI clocking logic shows how older codecs often combine transport-format programming with internal sample-rate converter setup.

## `sources/bpf-next/sound/soc/codecs/cs42l73.h`
- Purpose: Register map, bitfields, DAI IDs, and helper macros for CS42L73.
- Important symbols: full register space from `CS42L73_DEVID_AB` to `CS42L73_IS2`, DAI helper macros `CS42L73_SPC(id)` and `CS42L73_MMCC(id)`, clock-source IDs `CS42L73_CLKID_MCLK1/2`, serial-port mode bits, powerdown bits, and device identity `CS42L73_DEVID`.
- Dependencies: Used throughout `cs42l73.c` and indirectly tied to `cirrus_read_device_id()` expectations.
- Integration role: This header explains how the implementation maps one generic code path across three serial ports by deriving register addresses from the DAI `id`.
- Risks: Because many control paths are computed via macros such as `CS42L73_SPC(id)` and `CS42L73_MMCC(id)`, off-by-one DAI IDs would silently target the wrong register pair. Some comments are noisy or typoed, so the macro names are more trustworthy than the prose.
- Study notes: Start here when decoding the multi-DAI code. The helper macros and port IDs make the structure of `cs42l73_set_dai_fmt()` and `cs42l73_pcm_hw_params()` much easier to follow.

## `sources/bpf-next/sound/soc/codecs/cs42l83-i2c.c`
- Purpose: Thin I2C transport/binding layer for CS42L83 that reuses the CS42L42 core driver logic but substitutes CS42L83-specific power-on register defaults.
- Important symbols: `cs42l83_reg_defaults`, `cs42l83_regmap`, `cs42l83_i2c_probe()`, `cs42l83_i2c_resume()`, and the `cs42l83_i2c_driver`. The only explicit default deviation called out is `CS42L42_MCLK_CTL`.
- Dependencies: Heavy dependency on unavailable CS42L42 core symbols from `cs42l42.h`: `struct cs42l42_private`, readable/volatile callbacks, page range, component/DAI objects, and common probe/remove/resume helpers.
- Integration role: It exists to bind the CS42L83 compatible string to the shared CS42L42 codec core while providing a distinct regmap default table and power-management hook.
- Risks: This file is only understandable in conjunction with the CS42L42 core, so behavior beyond registration and resume flow cannot be inferred here. There is no explicit `i2c_device_id` table, so matching appears OF-centric in this fragment.
- Study notes: Read this as a transport shim rather than a full codec driver. The design pattern is “shared core + per-chip reg-default overlay”.

## `sources/bpf-next/sound/soc/codecs/cs42l84.c`
- Purpose: ASoC codec driver for CS42L84 with playback/capture routing, PLL/BCLK-derived clock setup, headset plug/mic detection, and IRQ-driven jack reporting.
- Important symbols: `struct cs42l84_private`, `pll_ratio_table`, `cs42l84_pll_config()`, `cs42l84_mute_stream()`, `cs42l84_detect_hs()`, `cs42l84_irq_thread()`, `soc_component_dev_cs42l84`, and `cs42l84_dai`. Controls are small and focused on DAC volume and ADC conditioning; most complexity is in clocking and jack detection.
- Dependencies: ASoC/DAPM/jack APIs, regmap, I2C, GPIO descriptors, threaded IRQs, `cirrus_read_device_id()` from `cirrus_legacy.h`, and register definitions from `cs42l84.h`.
- Integration role: This driver combines codec streaming and headset-detection responsibilities. Machine drivers configure the single DAI, while the component can also report `SND_JACK_HEADSET` / `SND_JACK_HEADPHONE` via `.set_jack`.
- Risks: `set_sysclk()` actually stores the incoming value as `bclk`, so the semantic contract is unusual and easy for a machine driver to misuse. The headset-detection logic is timing-heavy, hardcoded to a CTIA-style routing choice, and ignores many regmap read/write return values. `cs42l84_set_jack()` immediately reports on `jk` without a visible NULL guard.
- Study notes: This file is best read in two passes: first the straightforward ASoC pieces (controls, DAPM, DAI ops), then the separate interrupt/detection state machine (`tip_state`, `ring_state`, `hs_type`). The PLL code also shows an explicit “only reconfigure when no streams are active” policy via `stream_use`.

## `sources/bpf-next/sound/soc/codecs/cs42l84.h`
- Purpose: Reverse-engineered style register/bitfield header for CS42L84, using 16-bit register addresses and numerous `FIELD_PREP`-friendly masks.
- Important symbols: identity and address constants (`CS42L84_DEVID`, `CS42L84_REVID`), clock/PLL registers (`CS42L84_CCM_*`, `CS42L84_PLL_*`), plug-detect and headset-switch blocks, ASP channel config registers, debounce constants, and timing constants such as `CS42L84_PLL_LOCK_TIMEOUT_US`.
- Dependencies: Consumed throughout `cs42l84.c`; relies on `<linux/bits.h>` and field packing macros from the C file.
- Integration role: Defines the low-level ABI the driver programs directly. The large address space and packed masks are central to both stream setup and headset detection.
- Risks: Some comments are explicitly uncertain, e.g. `CS42L84_PLL_LOCK_STATUS` says “probably bit 0x10”, which signals partial reverse engineering or incomplete documentation in this source subset. That uncertainty matters when auditing lock/error handling.
- Study notes: The header makes it clear that CS42L84 is structurally different from the older 8-bit-register codecs here. Understanding the headset block requires reading the switch, detect, and plug-status definitions together.

## `sources/bpf-next/sound/soc/codecs/cs42xx8-i2c.c`
- Purpose: Minimal I2C binding layer for the shared CS42448/CS42888 codec core.
- Important symbols: `cs42xx8_i2c_probe()`, `cs42xx8_i2c_remove()`, `cs42xx8_of_match`, `cs42xx8_i2c_id`, and `cs42xx8_i2c_driver`.
- Dependencies: Shared implementation from `cs42xx8.c`, regmap config and per-chip metadata from `cs42xx8.h`, plus runtime PM.
- Integration role: Chooses the correct `cs42xx8_driver_data` via OF/I2C match data, instantiates the regmap, calls the shared `cs42xx8_probe()`, then enables runtime PM.
- Risks: Probe depends on match data being present; otherwise it fails with `-EINVAL`. Since actual functionality is delegated to the shared core, transport-level debugging needs both this file and `cs42xx8.c`.
- Study notes: This is a good example of a clean split between bus glue and codec core. The only real logic here is match-data lookup and PM enablement.

## `sources/bpf-next/sound/soc/codecs/cs42xx8.c`
- Purpose: Shared ASoC codec core for CS42448 and CS42888. It implements controls, DAPM, DAI ops, clock/rate validation, runtime PM, regulator/reset management, and shared component registration.
- Important symbols: `struct cs42xx8_priv`, `cs42xx8_ratios[]`, `cs42xx8_dai_ops`, `cs42xx8_driver`, exported `cs42xx8_regmap_config`, exported per-chip descriptors `cs42448_data` / `cs42888_data`, and the shared entrypoint `cs42xx8_probe()`.
- Dependencies: ASoC core/DAPM, regulators, clocks, GPIO reset, regmap, runtime PM, and macros/types from `cs42xx8.h`.
- Integration role: This is the real implementation behind both CS42448 and CS42888. The I2C wrapper just provides transport and match data; this file handles everything from chip-ID validation to runtime suspend/resume.
- Risks: `cs42xx8_dai` is a mutable static global that is modified in `cs42xx8_probe()` (`name` and `capture.channels_max`), so multiple instances or mixed chip variants share one DAI template and can interfere with each other. `cs42xx8_probe()` registers the component and then immediately sets the regmap to cache-only and disables regulators before returning, which means correct operation depends on runtime-PM resume sequencing. TDM is accepted only in slave mode and ADC quad-speed TDM is explicitly rejected.
- Study notes: The rate logic is worth studying: it validates both playback and capture ratios against one MCLK bucket so the codec can support simultaneous directions consistently. This file also shows how a shared codec core can add model-specific controls/widgets at component probe time based on `num_adcs`.

## `sources/bpf-next/sound/soc/codecs/cs42xx8.h`
- Purpose: Public header for the shared CS42xx8 driver family, defining register layout, bitfields, exported regmap/PM symbols, and the small `cs42xx8_driver_data` descriptor.
- Important symbols: `struct cs42xx8_driver_data`, `cs42xx8_probe()`, `cs42xx8_regmap_config`, chip-specific exported descriptors, and the register/bit macros from `CS42XX8_CHIPID` through `CS42XX8_MUTEC`.
- Dependencies: Used by both `cs42xx8.c` and `cs42xx8-i2c.c`; the exported declarations allow cross-file linkage of the shared core.
- Integration role: Defines the contract between the transport layer and the shared codec core, and between the core and hardware register map.
- Risks: The interface exposes mutable per-chip metadata (`name`, `num_adcs`) and a shared probe helper, so callers must pass consistent match data. The dense bitfield macros make the header authoritative for register semantics; misreading them in the `.c` file would be easy.
- Study notes: This header is especially useful when decoding `cs42xx8_hw_params()`, because the functional-mode and interface-format macros explain how the driver packs rate mode, MCLK bucket, and serial format into single registers.
