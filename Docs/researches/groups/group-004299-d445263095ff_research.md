## `sources/bpf-next/sound/soc/codecs/nau8540.c`
- Purpose: ASoC I2C driver for the NAU85L40/NAU8540 capture codec; exposes a single `nau8540-hifi` DAI with 1-4 capture channels.
- Important symbols/config: regmap access policy via `nau8540_{readable,writeable,volatile}_reg`; reset/default state in `nau8540_reg_defaults`; DAPM graph in `nau8540_dapm_widgets/routes`; DAI behavior in `nau8540_dai_ops`; FLL/sysclk programming in `nau8540_calc_fll_param`, `nau8540_fll_apply`, `nau8540_set_pll`, `nau8540_set_sysclk`.
- Dependencies: Linux `i2c`, `regmap`, ALSA SoC core/DAPM, OF matching; all hardware constants come from `nau8540.h`.
- Integration role: bridges userspace mixer/PCM operations to codec register programming, including capture routing, TDM slot selection, OSR-based rate limits, and power sequencing for microphone PGAs/ADCs.
- Risks/study notes: sample-rate validity depends on current OSR register state; `set_tdm_slot` only supports 4-slot TX layouts and rejects mixed low/high nibble masks; capture start does peak-register-based “channel recovery” that can fail with `-EIO`; several paths rely on hardcoded sleeps/delays during analog bring-up and reset.

## `sources/bpf-next/sound/soc/codecs/nau8540.h`
- Purpose: register map, bitfields, clock-source enums, and small driver-private structs for NAU8540.
- Important symbols/config: register addresses `NAU8540_REG_*`; clock/FLL/I2S/TDM masks; clock-source enum `NAU8540_CLK_*`; state containers `struct nau8540`, `struct nau8540_fll`, `struct nau8540_fll_attr`, `struct nau8540_osr_attr`.
- Dependencies: consumed directly by `nau8540.c`; defines the ABI between driver logic and codec register layout.
- Integration role: centralizes all hardware encoding used by regmap updates and DAPM/DAI configuration.
- Risks/study notes: a few names/comments are typo-prone (`RIGTH`, `PCM_CTRL1 (0x12)` comment) but semantically clear; there is no higher-level validation here, so bad bit combinations are possible if callers misuse masks.

## `sources/bpf-next/sound/soc/codecs/nau8810.c`
- Purpose: ASoC I2C driver for NAU8810-family codecs (`nau8810`, `nau8812`, `nau8814`) with playback, capture, analog mixers, EQ, ALC, and optional PLL-based sysclk.
- Important symbols/config: 7-bit/9-bit regmap in `nau8810_regmap_config`; custom EQ byte control handlers `nau8810_eq_get/put`; mixer/DAPM topology in `nau8810_dapm_widgets/routes`; clock setup in `nau8810_set_sysclk`, `nau8810_calc_pll`, `nau8810_set_pll`, `nau8810_mclk_clkdiv`; bias sequencing in `nau8810_set_bias_level`.
- Dependencies: ALSA SoC/DAPM, I2C/regmap, OF matching; all register definitions and private state come from `nau8810.h`.
- Integration role: registers `nau8810-hifi`, maps ALSA controls to codec features, and dynamically chooses either direct MCLK division or PLL-derived internal clocking based on runtime configuration.
- Risks/study notes: EQ uses manual endian conversion because regmap raw 9-bit access is unsuitable; probe does a reset but no visible device-ID validation; sample-rate encoding collapses 44.1/48 kHz to default register state; `pcm_hw_params` silently treats 16-bit as default and does not explicitly reject unexpected widths beyond the switch cases.

## `sources/bpf-next/sound/soc/codecs/nau8810.h`
- Purpose: register/bitfield definitions and private driver structs for the NAU8810 family.
- Important symbols/config: `NAU8810_REG_*` addresses; interface/clock/PLL/ALC/EQ masks; clock-source enum `NAU8810_SCLK_{MCLK,PLL}`; `struct nau8810_pll` and `struct nau8810`.
- Dependencies: used exclusively by `nau8810.c` in this subset.
- Integration role: describes the 7-bit register / 9-bit value hardware model that shapes the custom EQ control path and all `regmap_update_bits` usage.
- Risks/study notes: many fields are intentionally low-level and expose raw hardware encoding; some behavior in the C file uses implicit defaults rather than exhaustive masks, so this header is necessary to reason about those defaults correctly.

## `sources/bpf-next/sound/soc/codecs/nau8821.c`
- Purpose: newer NAU88L21 codec driver with playback/capture, FLL/sysclk control, DMIC support, BIQ/DRC controls, jack/button detection, IRQ handling, and board quirks.
- Important symbols/config: module-level quirk handling via `nau8821_quirk` and `quirk_override`; regmap policy/defaults; BIQ control handlers `nau8821_biq_coeff_get/put`; DAPM event hooks for DMIC, ADC delays, charge pump, TESTDAC gating, and single-ended left input; DAI ops in `nau8821_dai_ops`; jack-detect flow in `nau8821_interrupt`, `nau8821_jdet_work`, `nau8821_enable_jack_detect`; property parsing in `nau8821_read_device_properties`.
- Dependencies: I2C/regmap, ALSA SoC/jack APIs, OF/ACPI device properties, DMI quirk matching, delayed work, threaded IRQs.
- Integration role: registers `nau8821-hifi`, exposes an exported jack-detect hook for machine drivers, and coordinates codec clocks with headset detection so interrupts and audio paths can coexist.
- Risks/study notes: IRQ/jack logic is stateful and timing-sensitive, with several hardcoded delays and mode flips; `nau8821_quirk` is global rather than per-device; internal-clock fallback is only enabled in some jack-present states; property defaults materially affect analog behavior (`adc_delay`, micbias, DMIC threshold, debounce).

## `sources/bpf-next/sound/soc/codecs/nau8821.h`
- Purpose: full register map, bitfields, codec-private state, and exported API declaration for NAU8821.
- Important symbols/config: `NAU8821_R*` register addresses; FLL, I2S, DRC, DMIC, jack-detect, bias, boost, and power-up masks; clock-source enum `NAU8821_CLK_*`; `struct nau8821`; public `nau8821_enable_jack_detect`.
- Dependencies: shared by `nau8821.c` and any caller using the exported jack-detect symbol.
- Integration role: defines the hardware contract for the driver’s complex clocking, interrupt, and analog power-sequencing logic.
- Risks/study notes: some macros are typo-prone or suspicious (`NAU8821_CLK_DAC_INV`, `CHANRGE` spelling), so callers should verify intended shift/mask semantics before reuse; the struct mixes runtime audio state, IRQ state, and firmware-supplied properties, which is useful when tracing resume/jack issues.

## `sources/bpf-next/sound/soc/codecs/nau8822.c`
- Purpose: ASoC I2C driver for NAU8822 with stereo playback/capture, multiple analog output mixers, EQ/ALC, optional external `mclk`, PLL support, and optional speaker BTL configuration.
- Important symbols/config: 7-bit/9-bit regmap and defaults; custom EQ control path `nau8822_eq_get/put`; DAPM graph for left/right/AUX outputs and capture path; clock logic in `nau8822_calc_pll`, `nau8822_set_pll`, `nau8822_set_dai_sysclk`, `nau8822_config_clkdiv`; update-bit handling in `update_reg`; OF property check for `nuvoton,spk-btl` in `nau8822_probe`.
- Dependencies: ALSA SoC/DAPM, I2C/regmap, optional common clock framework `mclk`, OF matching; register layout and private structs are defined in `nau8822.h`.
- Integration role: registers `nau8822-hifi`, chooses MCLK or PLL-backed master clocking, and wires user controls into a large analog routing matrix.
- Risks/study notes: `nau8822_calc_pll` mutates `scal_sel` inside the loop and also uses it as the loop bound, so PLL-scaler search can terminate early after the first valid candidate; `set_dai_fmt` uses raw literal bit patterns instead of named macros; suspend/resume relies on regcache dirty/sync plus forced bias transitions rather than cache-only mode.

## `sources/bpf-next/sound/soc/codecs/nau8822.h`
- Purpose: register definitions, bitfields, PLL state, and driver-private data for NAU8822.
- Important symbols/config: `NAU8822_REG_*` addresses; interface/clocking/sample-rate/PLL/ALC/EQ masks; clock-source enum `NAU8822_CLK_{MCLK,PLL}`; `struct nau8822_pll`; `struct nau8822`.
- Dependencies: consumed by `nau8822.c`.
- Integration role: provides the hardware encoding layer for mixer, PLL, bias, and DAI operations.
- Risks/study notes: macro coverage is incomplete relative to the C file, which explains why some codec operations use raw bit literals; a comment mismatch exists for `NAU8822_REG_ADDITIONAL_CONTROL`; understanding which registers are “update-bit” latched requires cross-reading the C file’s `update_reg` list.
