## `sources/bpf-next/sound/soc/codecs/wm8978.c`
- Purpose: ASoC codec driver for WM8978 over I2C, exposing mixer controls, DAPM topology, DAI ops, clock/PLL handling, suspend/resume, and regmap-backed register programming.
- Important symbols/configuration: `struct wm8978_priv` stores `regmap`, `f_pllout`, `f_mclk`, `f_256fs`, `f_opclk`, `mclk_idx`, `sysclk`; `wm8978_reg_defaults[]` seeds regcache; `wm8978_snd_controls[]`, `wm8978_dapm_widgets[]`, and `wm8978_dapm_routes[]` define userspace-visible controls and signal graph; `wm8978_dai_ops` wires `hw_params`, mute, format, clkdiv, and sysclk callbacks.
- Clocking logic is the distinctive part: `pll_factors()`, `wm8978_enum_mclk()`, and `wm8978_configure_pll()` compute PLL N/K values, OPCLK divider, and MCLK divider index using datasheet-derived constraints; `wm8978_hw_params()` finalizes word length, filter-rate bits, and MCLK divisor once sample rate is known.
- Dependencies: Linux regmap, I2C core, ALSA SoC component/DAI/DAPM APIs, `do_div`, and register IDs from `wm8978.h`. No OF parsing beyond a simple compatible match.
- Integration role: Board/machine drivers are expected to call `.set_sysclk()` and possibly `.set_clkdiv()` before streaming; this codec can run directly from MCLK or from its internal PLL and can optionally drive OPCLK on GPIO1.
- Risks: clock setup is stateful across `set_sysclk`, `set_clkdiv`, and `hw_params`; unsupported or slightly off clock ratios degrade to warnings or `-EINVAL`; `hw_params()` does not reject unsupported widths explicitly if not matched, so unexpected widths depend on ALSA constraints upstream; bias-off preserves PLL unless suspend path forces full shutdown.
- Study notes: `update_reg[]` and probe-time bit-8 latching are important for synchronized stereo volume updates; suspend/resume relies on `regcache_mark_dirty()` and `regcache_sync()`; `wm8978_set_bias_level()` uses staged VMID charging and explicitly preserves PLL in normal bias-off because OPCLK may be shared.

## `sources/bpf-next/sound/soc/codecs/wm8978.h`
- Purpose: Minimal hardware definition header for WM8978 register addresses and driver-facing clock enums.
- Important symbols/configuration: register macros from `WM8978_RESET` through `WM8978_OUT4_MIXER_CONTROL`; `WM8978_MAX_REGISTER`; `enum wm8978_clk_id` for `WM8978_OPCLKRATE` and `WM8978_BCLKDIV`; `enum wm8978_sysclk_src` for `WM8978_MCLK` vs `WM8978_PLL`.
- Dependencies: consumed directly by `wm8978.c`; no bitfield masks are provided, so the C file uses literal masks and shifts extensively.
- Integration role: acts as the ABI between driver logic and register map layout; also defines control IDs expected by machine drivers calling `set_clkdiv()` or `set_sysclk()`.
- Risks: sparse abstraction compared with newer codec headers means more magic constants live in `wm8978.c`; `WM8978_CACHEREGNUM` exists but is not used in the visible driver, so it is mostly legacy metadata here.
- Study notes: unlike `wm8983.h`/`wm8985.h`, this header does not document bitfields, which makes clock and power sequencing code harder to audit without the datasheet.

## `sources/bpf-next/sound/soc/codecs/wm8983.c`
- Purpose: ASoC driver for WM8983 supporting both I2C and SPI transports, with fuller bitfield use than WM8978 and support for EQ/3D/ALC/OUT3/OUT4 paths.
- Important symbols/configuration: `struct wm8983_priv { regmap, sysclk, bclk }`; `wm8983_defaults[]` initializes the maple regcache; `wm8983_snd_controls[]` exposes a large ALSA control surface including `eqmode` via custom `eqmode_get/put`; `wm8983_dapm_widgets[]` and `wm8983_audio_map[]` model playback, capture, OUT3, and OUT4 routing.
- Clocking path: `wm8983_hw_params()` derives bit clock with `snd_soc_params_to_bclk()`, selects nearest supported sample-rate index from `srates[]`, matches `sysclk / rate` against `fs_ratios[]`, then chooses a BCLK divider from `bclk_divs[]`; PLL programming is separated into `pll_factors()` and `wm8983_set_pll()`.
- Dependencies: ALSA SoC core, regmap, I2C and optional SPI core, and the extensive field macros in `wm8983.h`.
- Integration role: component driver registers one DAI named `wm8983-hifi`; machine drivers must provide a compatible sysclk/PLL configuration or `hw_params()` fails on unsupported ratios. `eqmode_put()` temporarily powers down ADCs/DACs before changing the EQ/3D mode bit.
- Risks: sample-rate programming snaps to nearest entry in `srates[]`, not exact validation; DSP_A/B are parsed in the format switch but then explicitly rejected; PLL rounding and MCLK/BCLK ratio matching are exact-match oriented and may reject otherwise usable clock trees.
- Study notes: probe does extra safety initialization by muting outputs, setting PGAs low, enabling DAC soft mute, and setting `BIASCUT`; unlike wm8978, no explicit suspend/resume callbacks are defined, bias sequencing handles cache sync during standby transitions.

## `sources/bpf-next/sound/soc/codecs/wm8983.h`
- Purpose: Rich register and bitfield definition header for WM8983.
- Important symbols/configuration: full register map macros plus per-field `MASK`, `SHIFT`, and `WIDTH` constants for clocking, power, routing, EQ, PLL, bias, and output control; `enum clk_src` defines `WM8983_CLKSRC_MCLK` and `WM8983_CLKSRC_PLL`.
- Dependencies: used pervasively by `wm8983.c` for nearly all register writes and updates.
- Integration role: provides the stable symbolic interface for driver code and any external users passing clock source IDs into `.set_sysclk()`.
- Risks: repeated macro names like `WM8983_DACVU`, `WM8983_ADCVU`, `WM8983_OUT1VU`, `WM8983_OUT2VU`, and `WM8983_NFU` are reused across multiple register comments; that is normal for generated headers but can confuse grep-based audits.
- Study notes: this header is far more self-describing than `wm8978.h`; the driver’s logic is easiest to follow by reading field macros around `CLOCK_GEN_CONTROL`, `ADDITIONAL_CONTROL`, `PLL_*`, `POWER_MANAGEMENT_*`, and `EQ1_LOW_SHELF`.

## `sources/bpf-next/sound/soc/codecs/wm8985.c`
- Purpose: Shared ASoC codec driver for WM8985 and WM8758, with runtime differentiation of feature set and regulator-managed power sequencing.
- Important symbols/configuration: `enum wm8985_type { WM8985, WM8758 }`; `struct wm8985_priv` adds `supplies[4]`, `dev_type`, `sysclk`, and `bclk`; `wm8985_common_snd_controls[]` are always registered, while `wm8985_specific_snd_controls[]`, auxiliary widgets, and AUX routes are added only for WM8985 via `wm8985_add_widgets()`.
- Clocking/data path: `wm8985_hw_params()` mirrors wm8983 logic with `fs_ratios[]`, `srates[]`, and `bclk_divs[]`; `wm8985_set_pll()` computes N/K and enables `CLKSEL` to PLL; `wm8985_set_sysclk()` can explicitly switch back to MCLK and disable PLL.
- Dependencies: ALSA SoC, regmap, I2C/SPI, regulator bulk API, and register/bitfield definitions from `wm8985.h`.
- Integration role: the probe path requests/enables `DCVDD`, `DBVDD`, `AVDD1`, and `AVDD2`, resets the chip, latches update bits, enables `BIASCUT`, and then conditionally extends the control/DAPM model depending on device type. I2C match data selects WM8985 vs WM8758 behavior.
- Risks: driver comments note OUT3/OUT4 mixer controls are still TODO; type-specific behavior is partly encoded by truncating control arrays with `ARRAY_SIZE(...)-1`, which is compact but easy to break during future edits; `wm8985_set_pll()` does not explicitly disable PLL before reprogramming as wm8983 does.
- Study notes: bias sequencing is more hardware-aware than wm8983, using regulators plus anti-pop/thermal shutdown setup; `eqmode_put()` additionally sets `M128ENB` before toggling EQ/3D mode, which is a WM8985-specific sequencing detail worth checking against the datasheet.

## `sources/bpf-next/sound/soc/codecs/wm8985.h`
- Purpose: Register and bitfield definitions for the WM8985/WM8758 family, including family-specific fields sharing register locations.
- Important symbols/configuration: register macros through `WM8985_BIAS_CTRL`; large generated-style field macro set; `enum clk_src` for MCLK/PLL; `WM8985_PLL` constant; WM8758-specific fields such as `WM8758_OPCLKDIV_MASK`, `WM8758_HP_COM`, and `WM8758_OUT3ENDEL` coexist with WM8985 fields.
- Dependencies: consumed by `wm8985.c`; necessary for both common and type-specific register programming.
- Integration role: exposes the symbolic hardware contract that lets one source file drive two related codecs with shared and divergent capabilities.
- Risks: mixed WM8985 and WM8758 definitions in one header make it easy to use the wrong field for a given device path; some register comments reflect overlapping semantics at the same address depending on chip variant.
- Study notes: to understand the dual-device logic in `wm8985.c`, focus on fields around `OUTPUT_CTRL0`, `OUT4_TO_ADC`, `GPIO_CONTROL`, and `BIAS_CTRL`, where WM8758-specific behavior is most visible.

## `sources/bpf-next/sound/soc/codecs/wm8988.c`
- Purpose: Older-style ASoC driver for WM8988 with regcache-backed write-only register access, mixer-heavy routing, and SYSCLK-dependent sample-rate constraints.
- Important symbols/configuration: `struct wm8988_priv { regmap, sysclk, sysclk_constraints }`; `wm8988_reg_defaults[]` captures the non-readable register state; large control set covers bass/treble/3D/ALC/de-emphasis/volumes; DAPM graph includes input muxes, differential mode, mono ADC muxing, left/right mixers, and an LRC post event.
- Clock/sample-rate handling differs from wm8983/8985: `coeff_div[]` is a hardcoded table of `(mclk, rate) -> sr/fs/usb` settings; `wm8988_set_dai_sysclk()` selects one of three allowed rate constraint lists based on MCLK family; `wm8988_pcm_startup()` enforces those constraints; `wm8988_pcm_hw_params()` looks up the exact coefficient and optionally retries with `sysclk / 2`.
- Dependencies: ALSA SoC DAPM/component/DAI APIs, regmap, I2C/SPI core, and register constants from `wm8988.h`.
- Integration role: machine drivers must call `.set_sysclk()` during initialization or startup fails; once configured, the driver constrains ALSA runtime rates to what the current MCLK can synthesize.
- Risks: rate tables are manual and include suspicious entries in `rates_12[]` such as `41100` and duplicate `48000`; no 32-bit format support even though newer siblings support it; duplicated route entries for left/right line muxes increase maintenance noise.
- Study notes: `wm8988_lrc_control()` is a small but non-obvious DAPM post event that flips `ADCTL2` depending on whether DACs are active; this driver leans more on exact tables than computed PLL/divider math.

## `sources/bpf-next/sound/soc/codecs/wm8988.h`
- Purpose: Compact register-address header for WM8988.
- Important symbols/configuration: address macros for all registers touched by the driver, `WM8988_NUM_REG`, and `WM8988_SYSCLK`.
- Dependencies: used by `wm8988.c`; unlike the newer headers, it does not define masks/shifts, so the C file contains literal bit values for most programming.
- Integration role: provides the register namespace required by regmap config, control definitions, routing logic, and DAI callbacks.
- Risks: low abstraction means bit semantics are distributed through `wm8988.c`; auditing correctness requires cross-checking magic constants with the datasheet.
- Study notes: this header reflects an older driver style in the same codec family lineage; comparing it with `wm8983.h`/`wm8985.h` shows the shift from bare register IDs to generated bitfield metadata.
