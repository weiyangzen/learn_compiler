## `sources/bpf-next/sound/soc/codecs/tscs454.h`
- Purpose: pure register/bitfield definition header for the TSCS454 ASoC codec. It encodes the chip’s paged register space, register addresses, and field/value constants that a `.c` driver can use as a hardware ABI layer.
- Important symbols: `VIRT_PAGE_BASE()`, `VIRT_ADDR()`, and `ADDR()` implement the virtual paged address scheme; `R_*` names map nearly the full device register file; `FB_*`/`FM_*`/`FV_*` triplets define field bit positions, masks, and encoded values.
- Visible organization: page 0 covers clocks/I2S/TDM/power/muxing/IRQs, later pages cover analog input/output, thermal/PWM/protection, and large DSP/effects blocks for speaker/DAC/sub paths. Speaker/DAC/Sub EQ/MBC/compressor/limiter/expander sections are structurally parallel.
- Integration role: this header is the central source of truth for register programming. Any caller will compose values from masks and encoded constants rather than hardcoding numbers.
- Risks: very large flat macro namespace makes mix-ups easy; page-aware addressing is subtle; many fields repeat with near-identical names across speaker/DAC/sub blocks; the include guard name `__REDWOODPUBLIC_H__` does not match the filename/device naming and could confuse maintenance.
- Study notes: treat `FB_` as shift metadata and `FM_` as mask metadata, not direct values; repeated aliases like `AUDIOMUX1_I2SMUX_*`, `PWRM2_I2S*`, and `*_EQEN_*` suggest the `.c` driver likely normalizes multi-instance logic across interfaces and DSP blocks.

## `sources/bpf-next/sound/soc/codecs/twl4030.c`
- Purpose: full ASoC codec driver for TWL4030, covering register I/O, board-specific initialization, DAPM graph construction, playback/capture/voice DAI configuration, and pop/noise mitigation sequences.
- Important state: `struct twl4030_priv` tracks codec power, APLL refcount, coupled playback/capture configuration, sysclk, output enable state, and a small cache for output control registers; `struct twl4030_board_params` carries DT-derived delays, offset-cancel settings, and external headset mute wiring.
- Register access model: `twl4030_read()` and `twl4030_write()` selectively cache output-path registers whose hardware contents are forced to zero while muted. `twl4030_can_write_to_chip()` gates writes based on whether the associated amplifier path is currently enabled.
- Initialization flow: `twl4030_init_chip()` reads board params from a `codec` child node, optionally acquires a `ti,hs_extmute` GPIO or repurposes TWL4030 GPIO6, enables anti-pop behavior, programs default routing, and runs offset cancellation with polling on `TWL4030_REG_ANAMICL`.
- DAPM/integration role: the file builds a large internal route map for analog mixers, digital loopbacks, headset/handsfree/carkit/earpiece/vibra paths, mic routing, and virtual AIF/APLL supplies. It registers two DAIs: `twl4030-hifi` and `twl4030-voice`.
- DAI behavior: hi-fi playback/capture share one hardware configuration, so startup/hw_params couple the second stream to the first via constraints. Four-channel mode is only allowed in option1 plus TDM format. Voice mode is a separate interface restricted to 26 MHz sysclk and codec option2.
- Important helpers: `headset_ramp()` and `handsfree_ramp()` implement explicit power-up/down sequences to reduce pop noise; custom `snd_soc_get/put_volsw*_twl4030()` translate the codec’s non-linear output gain encoding.
- Dependencies: Linux TWL MFD/audio helpers (`twl_i2c_*`, `twl4030_audio_*`, `twl_set_regcache_bypass`), GPIO descriptors, DT APIs, and standard ALSA SoC/DAPM control macros.
- Risks: many low-level I2C reads/writes ignore return codes; `apll_enabled` is a raw refcount with no underflow protection if DAPM events ever get unbalanced; board-parameter values are used with minimal validation; playback/capture coupling is global and can surprise machine drivers; offset-cancel polling uses fixed timing/iteration limits.
- Study notes: the macro-generated `TWL4030_OUTPUT_PGA()` event handlers are central to understanding why some register writes are cached instead of sent immediately; power toggling around format/rate changes is deliberate because some register updates are only safe while the codec is off.

## `sources/bpf-next/sound/soc/codecs/twl6040.c`
- Purpose: ASoC codec driver for TWL6040 with multiple playback/capture DAIs, PLL/rate management, headset/handsfree/vibra routing, muted-write caching for downlink paths, and headset jack reporting.
- Important state: `struct twl6040_data` stores power state, selected PLL source, user-selected PLL power mode, headset power mode/lock, downlink unmute flags, cached DL1/DL2 control registers, sysclk inputs, jack work state, and a mutex for jack report synchronization.
- Register access model: `twl6040_read()` and `twl6040_write()` cache path registers `HSLCTL..HFRCTL`; `twl6040_can_write_to_chip()` blocks writes to DL1/DL2 registers while the corresponding path is muted, so software state is preserved and later restored.
- Initialization/power: `twl6040_init_chip()` reads trim registers, forces saner microphone defaults, and lowers first-playback gains to help ramp logic. `twl6040_set_bias_level()` powers the codec, switches standby to LPPLL, and sets external boost via `GPOCTL`.
- DAPM/integration role: the file declares capture muxes, mic/AFM amplifiers, HSDAC/HFDAC/vibra DACs, output drivers, and routes for legacy playback/capture plus split UL/DL/vibra streams. It registers five DAIs: legacy, UL, DL1, DL2, and vibra.
- DAI behavior: startup constrains rates based on `pll_power_mode`; `hw_params()` maps sample rates to either 17.64 MHz or 19.2 MHz sysclk; `prepare()` programs the PLL via `twl6040_set_pll()`. `mute_stream()` powers down entire DL1/DL2 analog paths and flips `dl*_unmuted`.
- Event logic: `twl6040_hs_dac_event()` turns both headset DAC sides on/off together to avoid DC-pop; `twl6040_ep_drv_event()` temporarily locks headset power mode to high-performance while the earphone driver is active.
- Jack detection: IRQ handler only schedules delayed work; `twl6040_accessory_work()` reads `STATUS` after 200 ms and reports through `snd_soc_jack_report()`. Exported `twl6040_hs_jack_detect()` wires external users into that mechanism.
- Dependencies: TWL6040 MFD APIs (`twl6040_reg_*`, `twl6040_set_pll`, `twl6040_power`, `twl6040_get_revid`), ALSA SoC/DAPM, threaded IRQs, delayed work.
- Risks: `pll_power_mode` and the actual `pll` selected by `set_sysclk()` are related but stored separately, so control-plane mismatch is possible; jack debounce is fixed; muted register writes are cached rather than applied, which is correct but easy to forget when debugging path state.
- Study notes: DL1 roughly maps to headset/earpiece, DL2 to handsfree, and the exported helpers in the companion header are the public integration surface used by machine drivers or other codec-adjacent code.

## `sources/bpf-next/sound/soc/codecs/twl6040.h`
- Purpose: small public header exposing TWL6040 helper APIs and trim-field utilities used outside the codec driver.
- Important symbols: `enum twl6040_trim` indexes the readable trim registers; `TWL6040_HSF_TRIM_LEFT()` and `TWL6040_HSF_TRIM_RIGHT()` extract packed nibble trim values.
- Exported integration points: `twl6040_get_dl1_gain()`, `twl6040_hs_jack_detect()`, `twl6040_get_clk_id()`, `twl6040_get_trim_value()`, and `twl6040_get_hs_step_size()` form the visible driver API.
- Dependencies: requires `struct snd_soc_component` and `struct snd_soc_jack` from ALSA headers included by consumers.
- Risks: the API is intentionally narrow; callers must understand that returned gain/clock/trim values are driver-defined abstractions, not generic ALSA concepts.
- Study notes: this header is effectively the contract between `twl6040.c` and board/machine code.

## `sources/bpf-next/sound/soc/codecs/uda1334.c`
- Purpose: minimal GPIO-controlled DAC driver for UDA1334. There is no register bus here; control is via external `mute` and `deemph` GPIOs plus ALSA rate/format constraints.
- Important state: `struct uda1334_priv` stores the GPIO descriptors, sysclk, and a runtime-generated list of supported sample rates derived from MCLK/LRCLK ratios.
- DAI behavior: `uda1334_set_dai_sysclk()` computes valid sample rates from `lrclk_ratios[]` and filters them to standard ALSA rates; `startup()` rejects streams until sysclk is configured and applies the computed rate constraint; `set_fmt()` accepts only I2S, normal polarity, codec-as-clock-consumer (`CBC_CFC`).
- Controls/DAPM: one user control toggles playback deemphasis through `SOC_SINGLE_BOOL_EXT`; DAPM is just `DAC -> LINEVOUTL/R`.
- Integration role: platform driver with DT match `nxp,uda1334`; machine drivers are expected to call `set_sysclk()` before use and supply the required GPIOs.
- Dependencies: GPIO descriptor API, ALSA SoC core, OF matching.
- Risks: both `mute` and `deemph` GPIOs are mandatory at probe; supported-rate discovery is entirely sysclk-derived, so a bad clock configuration makes the codec unusable; mute is toggled in both startup/shutdown and `mute_stream()`, so board-level GPIO polarity must be correct.
- Study notes: this is a good example of a “logic-only” codec driver where the Linux component primarily constrains PCM parameters and exposes board-wired control lines.

## `sources/bpf-next/sound/soc/codecs/uda1342.c`
- Purpose: I2C/regmap-based full-duplex codec driver for UDA1342 with a single hifi DAI, shared playback/capture configuration, and runtime-PM-aware register caching.
- Important state: `struct uda1342_priv` keeps `sysclk`, stored DAI format, a provider/consumer substream pairing model, the regmap, and the owning `i2c_client`.
- Duplex coupling: `startup()` makes the first-opened substream the provider and constrains the second to the provider’s rate and sample bits; `hw_params()` is a no-op for the consumer side, so one stream effectively owns hardware configuration.
- Hardware programming: `hw_params()` encodes the `sysclk / fs` ratio (256/384/512 only) and DAI format/word length into register `0x00`. Right-justified mode supports 16/18/20-bit widths; I2S and left-justified are also supported.
- DAI constraints: `set_dai_sysclk()` accepts any clock between `256*8k` and `512*48k`, deferring exact validation to `hw_params()`; `set_dai_fmt()` requires full codec-consumer mode (`BC_FC`) and stores the format for later because width-dependent bits are programmed in `hw_params()`.
- Controls/DAPM: only simple volume controls are exposed; DAPM is minimal, with one ADC and one DAC connected to four VIN inputs and stereo outputs.
- Dependencies: regmap over I2C, runtime PM helpers, ALSA SoC. Device matching supports both I2C ID and OF compatible `nxp,uda1342`.
- Risks: the mask macros in `uda1342.h` (`STATUS0_DAIFMT_MASK`, `STATUS0_SYSCLK_MASK`) are defined as complemented values and then passed to `regmap_update_bits()`, which expects normal bit masks; that is a strong correctness risk in the visible code. Stream coupling constrains only rate and sample bits, not channels. The driver uses raw register numbers in several places instead of the symbolic header names.
- Study notes: `reg_default` contents show the driver relies heavily on regmap cache/state retention rather than elaborate DAPM event programming.

## `sources/bpf-next/sound/soc/codecs/uda1342.h`
- Purpose: symbolic register map and bit definitions for the UDA1342 driver.
- Important symbols: register addresses `UDA1342_CLK` through `UDA1342_RESET`; many `R00_*`, `R01_*`, `R02_*`, `R13_*`, `R14_*`, `R21_*`, `R22_*`, `R23_*` flag bits; simple DAI role constants; `STATUS0_DAIFMT_MASK` and `STATUS0_SYSCLK_MASK`.
- Integration role: intended to give readable names for register programming in `uda1342.c`, though the implementation only uses a subset.
- Risks: `UDA1342_MIXVOL` and `UDA1342_MODE` both alias `0x12`, which may be intentional but needs care. More importantly, `STATUS0_*_MASK` are inverse masks, which is unusual for Linux register update helpers and likely error-prone.
- Study notes: the header looks broader than the current driver, suggesting partial support for the chip’s full feature set.

## `sources/bpf-next/sound/soc/codecs/uda1380.c`
- Purpose: feature-rich I2C ASoC codec driver for UDA1380 with manual register caching, optional power/reset GPIO handling, mixer/ADC/DAC controls, DAPM routing, and three DAI exposure modes.
- Important state: `struct uda1380_priv` stores the component pointer, selected DAC clock source, delayed flush work item, I2C client, software register cache, and optional `power`/`reset` GPIOs. The default cache image is `uda1380_reg[]`.
- Register/cache model: `uda1380_read_reg_cache()` is the component read callback; `uda1380_write()` updates cache, skips hardware writes to mixer/interpolator/decimator regs while the component is inactive, sends I2C writes, then reads back for verification. Dirty mixer-ish registers are tracked and later flushed by `uda1380_flush_work()`.
- DAPM/controls: exposes many playback/capture controls, enums for de-emphasis/input/output/mixer modes, analog mixer routing, headphone driver, ADC/DAC paths, and AGC/DC-filter settings. DAPM graph supports direct DAC output or analog-mixer output plus capture from line/mic paths.
- DAI behavior: one full-duplex DAI plus split playback-only and capture-only DAIs. `set_fmt_*()` variants configure serial format differently depending on whether playback, capture, or both sides share the interface. `pcm_hw_params()` enables DAC/ADC/decimator/interpolator clocks and configures WSPLL divider when selected.
- Power management: `set_bias_level()` powers bias in ON/PREPARE, performs reset/sync on STANDBY transitions from OFF, and drops external power GPIO in OFF while marking mixer-side cache entries dirty for later resync.
- Dependencies: raw I2C transfers, GPIO descriptor API, device property API (`dac-clk` with `"wspll"`), ALSA SoC/DAPM/workqueues.
- Risks: `uda1380_cache_dirty` is a file-global static bitmask, not per-device, so multiple codec instances would share dirty-state and race. `uda1380_write()` performs synchronous readback verification on every write, which is robust but costly. Some register writes are deferred until the component is active, so bugs can look like “writes vanished” unless the cache/flush logic is understood.
- Study notes: the delayed work path is central: triggers update only cached mixer bits and schedule a flush, which matches the hardware rule that some blocks must only be programmed while the DAI is active.

## `sources/bpf-next/sound/soc/codecs/uda1380.h`
- Purpose: register map and bit definitions for UDA1380, shared by the codec driver.
- Important symbols: full register address set (`UDA1380_CLK` … `UDA1380_RESET`), `UDA1380_CACHEREGNUM`, and flag bits for clock enables, serial format selection, power control, mute/silence, ADC path selection, and AGC/DC-filter controls.
- Integration role: used heavily by `uda1380.c` to define cache indexes, DAI format bits, power/bias transitions, and user controls.
- Risks: unlike `uda1342.h`, this header’s masks are conventional and directly usable, but many bit names are terse and tied closely to the datasheet naming, so misuse is still easy without cross-referencing the route/control code.
- Study notes: the register layout matches the driver’s split between low registers always synchronized at power-on and higher mixer/decimator/interpolator registers that can remain dirty until a stream becomes active.
