## `sources/bpf-next/sound/soc/codecs/ak4613.c`
- Purpose: ASoC I2C codec driver for AK4613, exposing up to 12-channel playback and 4-channel capture with limited TDM support. The file is heavily shaped by Renesas-specific wiring/testing constraints documented in the header comment.
- Important symbols: `struct ak4613_priv` holds runtime format state (`fmt`, `ctrl1`, `sysclk`, `rate`), board-derived config bits (`configs`), and a stream refcount `cnt`. `ak4613_iface[]` maps supported PCM widths/formats to `CTRL1.DIF`. `AK4613_CONFIG_*` macros pack board mode and connected `SDTIx` count into `priv->configs`.
- Core flow: `ak4613_parse_of()` derives analog single-ended/differential input/output bits and connected endpoint count; `ak4613_dai_set_fmt()` only accepts `LEFT_J`/`I2S` and slave clocking (`CBC_CFC`); `ak4613_dai_hw_params()` computes `CTRL2.DFS_*`, selects stereo vs TDM mode, then programs `CTRL1/CTRL2/ICTRL/OCTRL`; `ak4613_hw_constraints()` constrains runtime rates/channels from `sysclk`, active mode, and SDTI count.
- DAPM/integration: Defines six DACs, two ADCs, 12 analog outputs, 4 analog inputs, and a single DAI named `ak4613-hifi`. Uses regmap cache (`REGCACHE_RBTREE`), OF/I2C match tables, and component suspend/resume helpers.
- Special handling: `ak4613_dai_trigger()` schedules `dummy_write_work`, because datasheet-required dummy writes after power-down release cannot run in atomic trigger context. `ak4613_dummy_write()` waits `5 LR clocks` worth of time using `priv->rate` and rewrites power registers.
- Risks/study notes: TDM support is explicitly incomplete and guarded by comments/ifdefs rather than DT ABI. Only 24-bit samples are exposed (`SNDRV_PCM_FMTBIT_S24_LE`). `priv->cnt` gates format/channel stability across concurrent streams; review this carefully if adding asymmetric use cases. The delayed dummy-write workaround can temporarily leave playback volume at 0 dB.

## `sources/bpf-next/sound/soc/codecs/ak4619.c`
- Purpose: Newer stereo ASoC codec driver for AK4619, supporting 2 DACs, 2 ADCs, stereo/PCM bus formats, user controls for filters/de-emphasis, and source-routing muxes.
- Important symbols: `struct ak4619_priv` tracks `regmap`, `sysclk`, `playback_rate`, a rate constraint list, and software de-emphasis state `deemph_en`. Register-field macros describe interface format (`DCF_*`, `DIDL_*`, `DODL_*`), clock ratio (`FS_MASK`), and filter/mute selectors.
- Core flow: `ak4619_dai_set_fmt()` accepts slave-only mode plus `I2S`, `LEFT_J`, `DSP_A`, `DSP_B`, optionally BCLK inversion; `ak4619_dai_hw_params()` programs sample width into `AU_IFF2`, derives valid `SYS_CLK` mode from `sysclk/rate`, and updates playback de-emphasis via `ak4619_set_deemph()`. `ak4619_hw_constraints()` computes legal rates from `sysclk`.
- Controls/DAPM: Rich ALSA controls expose DAC/ADC/mic gains, transition times, mute bits, digital filters, HPF, hardware de-emphasis enums, plus a software “Playback De-Emphasis Switch”. DAPM models analog input mode muxes and DAC source muxes (`SDIN1/2`, `SDOUT1/2`).
- Integration role: I2C-bound component with OF/I2C IDs and regmap defaults (`REGCACHE_MAPLE`). Single DAI `ak4619-hifi` advertises stereo playback/capture and selectable format priorities via `auto_selectable_formats`.
- Risks/study notes: Clocking is strict; invalid `sysclk/rate` ratios fail `hw_params()`. Capture does not support 32-bit samples even though playback does. The file includes `<linux/gpio/consumer.h>` but visible code does not use GPIOs. Manual de-emphasis enums and the software deemphasis switch can overlap conceptually, so behavior should be checked if userspace toggles both.

## `sources/bpf-next/sound/soc/codecs/ak4642.c`
- Purpose: Simple ASoC codec driver for AK4642/AK4643/AK4648, limited to headphone output and stereo input use cases despite the chips having larger feature sets.
- Important symbols: `struct ak4642_drvdata` selects chip-specific regmap/defaults and whether “extended frequencies” are allowed; `struct ak4642_priv` stores the chosen variant and optional exported `mcko` clock. Register macros cover PLL selection, audio format, power, and MCKO divider programming.
- Core flow: `ak4642_dai_startup()` applies cookbook-style startup sequences from the datasheet for either playback or capture. `ak4642_dai_set_sysclk()` maps external clocks to PLL field values, rejecting unsupported extended rates on AK4642/4643. `ak4642_dai_set_fmt()` supports master/slave and `LEFT_J`/`I2S`. `ak4642_dai_hw_params()` derives MCKO rate from either the registered output clock or `rate * 256`, then writes `MD_CTL2` via `ak4642_set_mcko()`.
- DAPM/integration: Very small graph with DAC, headphone PGAs/switch, and a lineout mixer with an event hook `ak4642_lout_event()` that toggles power-save mode around PMU/PMD with a 300 ms delay. Suspend/resume use regcache only.
- Variant handling: Separate regmap configs and defaults for AK4642/4643/4648; probe picks them via OF/I2C match data. `ak4642_of_parse_mcko()` can publish a fixed-rate output clock from DT properties when `CONFIG_COMMON_CLK` is enabled.
- Risks/study notes: Driver behavior is intentionally narrow and non-generic. `ak4642_set_mcko()` returns `0` even if no divisor matched, so misconfiguration may silently leave clocking wrong. Startup/shutdown sequencing directly manipulates capture path power/ALC bits rather than leaning on DAPM.

## `sources/bpf-next/sound/soc/codecs/ak4671.c`
- Purpose: ASoC driver for AK4671, modeling a much richer analog routing matrix than the earlier AK46xx files: three output paths, four stereo input pairs, mic bias, analog loopback, DAC/ADC, and EQ/filter register defaults.
- Important symbols: `ak4671_reg_defaults[]` seeds a large regmap cache covering power, PLL/format, mixers, filters, EQ, PCM IF, and sidetone registers. Control TLVs expose output volumes and mic amp capture gain. DAPM mixer control arrays mirror per-output selectable sources.
- Core flow: `ak4671_hw_params()` updates sample-rate bits in `AK4671_PLL_MODE_SELECT0`; `ak4671_set_dai_sysclk()` programs PLL source frequency; `ak4671_set_dai_fmt()` handles master/slave plus `I2S`, `LEFT_J`, and `DSP_A`, writing both PLL mode and format registers.
- DAPM/integration: Extensive DAPM graph with three output mixer families, LIN/RIN capture muxes, mic bias, mixing circuits for analog loop paths, and a `PMPLL` supply dependency for DAC/ADC widgets. `ak4671_out2_event()` toggles `AK4671_MUTEN` around output-2 power changes.
- Integration role: I2C codec with regmap cache (`REGCACHE_RBTREE`) and a single stereo-ish DAI (`ak4671-hifi`) that allows 1-2 channels, 16-bit samples, and common 8-48 kHz rates.
- Risks/study notes: Uses many symbolic fields from `ak4671.h`; format programming for `DSP_A` also forces `BCKP` and `MSBS`, so review combined bit semantics if extending formats. No OF table is present in visible code, only I2C ID matching.

## `sources/bpf-next/sound/soc/codecs/ak4671.h`
- Purpose: Local register/bitfield header for `ak4671.c`, defining the chip register map and symbolic values used for PLL, sample-rate, interface-format, and mute/power bits.
- Important symbols: Register addresses span `AK4671_AD_DA_POWER_MANAGEMENT` through `AK4671_SAR_ADC_CONTROL`. Key field groups are `AK4671_PLL_*`, `AK4671_FS_*`, `AK4671_M_S`, `AK4671_DIF_*`, `AK4671_BCKP`, `AK4671_MSBS`, and `AK4671_MUTEN`.
- Integration role: This header is the ABI between driver logic and hardware registers; `ak4671.c` depends on it for readable register programming and DAPM widget register references.
- Risks/study notes: Some definitions are sparse and not all register fields used by defaults are described here. `AK4671_DIF` only covers the low 2 bits; callers that also set `BCKP/MSBS` must preserve unrelated format bits carefully.

## `sources/bpf-next/sound/soc/codecs/ak5386.c`
- Purpose: Minimal ASoC platform driver for AK5386 ADC. There is no regmap/I2C programming; the driver mainly models supplies, reset/power-down GPIO behavior, and a capture-only DAI.
- Important symbols: `struct ak5386_priv` contains optional `reset_gpio` plus two bulk regulators (`va`, `vd`). DAPM only exposes `AINL/AINR` feeding `Capture`.
- Core flow: Component probe enables regulators; remove/suspend disable them. `ak5386_hw_params()` asserts reset/power-down GPIO high before capture because the datasheet requires clocks to be present when PDN is high. `ak5386_hw_free()` deasserts it after stream teardown.
- Integration role: Registered as a platform driver with OF compatible `asahi-kasei,ak5386`. The capture DAI supports 1-2 channels, 8 kHz-192 kHz, and several sample encodings up to 24-bit packed.
- Risks/study notes: `ak5386_set_dai_fmt()` only validates `LEFT_J` or `I2S`; it does not store format or configure hardware. Stream start relies on external clock provisioning outside this file. Because power is managed at component probe/remove and stream reset separately, suspend/runtime interactions should be checked in board integration.

## `sources/bpf-next/sound/soc/codecs/ak5558.c`
- Purpose: ASoC ADC driver for AK5558 and AK5552 variants, supporting multichannel capture, selectable TDM sloting, regulator/reset management, and runtime PM.
- Important symbols: `enum ak555x_type` distinguishes 8-channel and 2-channel variants. `struct ak5558_priv` stores regulators, regmap, reset GPIO, and current TDM slot configuration. Controls expose monaural mode and digital filter using variant-specific enums.
- Core flow: `ak5558_set_mcki()` forces automatic MCLK ratio selection. `ak5558_set_dai_fmt()` accepts `I2S`, `LEFT_J`, and `DSP_B`-style framing (mapped to MSB mode), with either codec/provider or codec/consumer clocking accepted but not separately programmed. `ak5558_set_tdm_slot()` derives `CONTROL2` mode from `slots * slot_width`. `ak5558_hw_params()` selects 24-bit vs 32-bit serial mode based on max of PCM width and slot width.
- DAPM/integration: Separate widget/route/control sets for AK5558 and AK5552; both expose analog inputs to `SDTO` via per-channel ADC widgets. Probe chooses the matching component/DAI by OF match data.
- Power management: Component probe clears reset and sets auto MCKI. Runtime suspend caches regmap, asserts reset, and disables supplies; runtime resume re-enables supplies, pulses reset, marks cache dirty, and syncs.
- Risks/study notes: `SNDRV_PCM_RATE_KNOT` is used with explicit startup constraints from `ak5558_rates[]`, including very high rates up to 2.8224 MHz. `set_dai_fmt()` accepts both slave/master masks but does not appear to switch hardware clock-master behavior. `slots`/`slot_width` are stored even if format is not true TDM.

## `sources/bpf-next/sound/soc/codecs/ak5558.h`
- Purpose: Register/bitfield header for AK5558/AK5552 control programming.
- Important symbols: Defines register addresses `AK5558_00_POWER_MANAGEMENT1` through `AK5558_05_DSD`, interface format bits (`AK5558_DIF_*`), sample width bit (`AK5558_BITS`), MCLK ratio fields (`AK5558_CKS_*`, `AK5558_CKS_AUTO`), and TDM mode bits (`AK5558_MODE_*`).
- Integration role: Used by `ak5558.c` to keep format, auto-clock, and TDM programming symbolic and variant-agnostic.
- Risks/study notes: `GENMASK(1, 1)`/`GENMASK(2, 2)` describe single-bit fields; extending to more serial modes would require header changes, not just driver logic.

## `sources/bpf-next/sound/soc/codecs/alc5623.c`
- Purpose: Large ASoC codec driver for Realtek ALC5621/5622/5623, with extensive analog routing, mixer/mux topology, PLL setup, power sequencing, and per-variant UI controls.
- Important symbols: `struct alc5623_priv` stores `regmap`, detected codec `id`, `sysclk`, and optional board-programmed `add_ctrl`/`jack_det_ctrl`. The file contains big control tables, DAPM routes, PLL divisor tables, and `coeff_div[]` for deriving stereo clock settings from `sysclk/rate`.
- Core flow: Probe verifies vendor IDs via direct regmap reads, infers variant, optionally imports platform/DT control register presets, then registers one component/DAI. `alc5623_set_dai_fmt()` programs master/slave, data format, and BCLK polarity. `alc5623_set_dai_pll()` chooses divisor entries for MCLK- or BCLK-sourced PLL. `alc5623_pcm_hw_params()` sets word length and stereo clock control from `sysclk`.
- DAPM/integration: Very rich graph with headphone, mono, speaker, aux, capture mixers, multiple muxes, per-variant speaker amp handling, and event-driven class-D enable via hidden index/data registers in `amp_mixer_event()`. Component probe dynamically adds control groups and routes depending on variant ID.
- Power/bias: `enable_power_depop()` executes a long analog bring-up sequence with delays and reserved-bit avoidance for ALC5622. `alc5623_set_bias_level()` uses explicit register writes rather than pure DAPM.
- Risks/study notes: Global mutable `alc5623_dai.name` is rewritten at probe based on detected chip, which is fragile if multiple variants probe concurrently. PLL tables are comment-labeled as inherited/original and “not sure of how good it is”. Several paths depend on magic values and undocumented indexed register access.

## `sources/bpf-next/sound/soc/codecs/alc5623.h`
- Purpose: Register and bitfield definitions for the ALC5621/5622/5623 family.
- Important symbols: Covers the full 16-bit register map, DAI control bits, power-management register fields, global clock/PLL definitions, GPIO/jack/misc control registers, and constants identifying PLL sources.
- Integration role: Central hardware contract for `alc5623.c`; almost every control, DAPM power bit, and PLL/clock path is expressed through this header.
- Risks/study notes: Many bit definitions are variant-sensitive, and comments note reserved or repurposed bits between 5621/5622/5623. Callers must preserve chip-specific reserved fields, especially in power management and depop paths.

## `sources/bpf-next/sound/soc/codecs/alc5632.c`
- Purpose: ASoC codec driver for Realtek ALC5632, structurally similar to `alc5623.c` but with voice DAC/ADC, DMIC support, different power/PLL/register layouts, and an expanded DAPM graph.
- Important symbols: `struct alc5632_priv` tracks `regmap`, detected `id`, and `sysclk`. `alc5632_reg_defaults[]` seeds many 16-bit registers. `alc5632_volatile_register()` identifies non-cacheable status/reset/vendor/EQ/indexed-data registers.
- Core flow: Probe reads vendor IDs, resets the part, stores variant ID, and registers component/DAI. `alc5632_set_dai_fmt()` supports master/slave plus `I2S`, `LEFT_J`, `DSP_A`, `DSP_B`. `alc5632_set_dai_pll()` selects PLL1 source/divisors from MCLK/BCLK/VBCLK. `alc5632_pcm_hw_params()` sets word length and DAC clock coefficient.
- DAPM/integration: Very large graph including HiFi and voice AIFs, voice DAC/ADC routing, DMIC mixers, speaker amp selection, ADC/I2S output muxing, and many playback/capture source combinations. Controls add gains, DMIC features, and mixer switches.
- Power/bias: `enable_power_depop()` uses a staged depop sequence similar to ALC5623 but writes different registers, including power-down status bits. Suspend/resume is lighter: only `resume` syncs the regcache in visible code.
- Risks/study notes: `coeff_div[]` contains only one supported `512*rate` entry, so `sysclk` combinations are far more limited than the accepted `set_sysclk()` values suggest. The driver accepts 32-bit samples in `ALC5632_FORMATS`, but `pcm_hw_params()` only handles 16/20/24-bit widths. Several comments call some registers undocumented.

## `sources/bpf-next/sound/soc/codecs/alc5632.h`
- Purpose: Register and field definition header for ALC5632, including analog routing controls, serial port settings, power domains, PLL/generic-purpose clocks, and miscellaneous control bits.
- Important symbols: Defines register addresses up to `ALC5632_MAX_REGISTER`, DAI formats/word lengths, power-management bit masks, PLL source selectors (`ALC5632_PLL_FR_*`), clock source controls, depop/mute bits, and voice-path related registers.
- Integration role: Supplies the symbolic interface used throughout `alc5632.c` for register programming, DAPM widget register references, and feature gating.
- Risks/study notes: Some symbolic names suggest undocumented or reverse-engineered behavior (`I2S_OUT_CTL`, vendor IDs, `PWR_DOWN_CTRL_STATUS`). There are also semantic overlaps between similarly named clock/power bits that require careful read-modify-write behavior.

## `sources/bpf-next/sound/soc/codecs/arizona-jack.c`
- Purpose: Jack-detection, microphone-detection, button-detection, and headphone-impedance identification support for Wolfson/Cirrus Arizona codecs. This is not a standalone codec driver; it is a support module wired into Arizona-based components via exported helpers.
- Important symbols: `arizona_jack_codec_dev_probe()` initializes `struct arizona_priv` state, regulators, GPIOs, delayed works, and detection capabilities based on `arizona->type/rev`. Core state machines revolve around `detecting`, `mic`, `hpdet_active`, `hpdet_done`, `jack_flips`, `micd_modes`, and `micd_ranges`.
- Detection flow: `arizona_jackdet()` handles insertion/removal, starts MICDET or HPDET identification, reports `SND_JACK_MECHANICAL`, and resets state on unplug. `arizona_micdet()` schedules `arizona_micd_detect()`, which chooses between initial mic/headset classification (`arizona_micdet_reading()`) and button handling (`arizona_button_reading()`). `arizona_hpdet_irq()` reads impedance results, optionally performs accessory identification via repeated measurements/GPIO toggling, and reports headphone vs lineout.
- Hardware programming: Uses regmap writes to MICDET/HPDET/JD registers, DAPM micbias force-enable/disable, runtime PM around active measurements, MICVDD regulator enable/bypass control, and optional polarity/ID GPIOs. `arizona_extcon_set_mode()` rotates between configured bias/source/GPIO polarity combinations.
- DT/platform integration: `arizona_extcon_device_get_pdata()` and `arizona_extcon_get_micd_configs()` populate `arizona->pdata` from firmware properties such as `wlf,hpdet-channel`, debounce, timeout, MICD configs, JD inversion, GPIO5 usage, and GPSW routing. `arizona_jack_set_jack()` is the external entry point to enable/disable detection for an `snd_soc_jack`.
- Risks/study notes: Complex asynchronous state machine with delayed works, IRQs, runtime PM, regulators, and DAPM locking; race handling on unplug-during-measurement is a major concern and explicitly managed in several paths. Different Arizona revisions/types change clamp behavior and HPDET conversion math. Button thresholds are quantized through `arizona_micd_levels[]`; malformed or unsorted platform ranges are rejected.
