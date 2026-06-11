## `sources/bpf-next/sound/soc/codecs/wm5100.c`

Linux ASoC codec driver for the Wolfson `WM5100` over I2C. This file owns device bring-up, clock/FLL programming, ALSA controls, DAPM graph construction, jack detection, optional GPIO exposure, IRQ handling, runtime PM, and component/DAI registration.

Important symbols and configuration:
- `struct wm5100_priv`: central driver state for `regmap`, regulators, GPIOs (`reset`, `ldo_ena`, `hp_pol`), clocks (`sysclk`, `asyncclk`), AIF async/symmetry flags, sample-rate slot refs, jack/FLL state, platform data, and optional `gpio_chip`.
- `wm5100_alloc_sr()` / `wm5100_free_sr()`: manage three shared sample-rate slots (`wm5100_sr_regs`) keyed by `wm5100_sr_code`; only accepts rates exactly represented and compatible with `sysclk`.
- `wm5100_set_fmt()` / `wm5100_hw_params()`: program AIF format, master/slave polarity, BCLK/LRCLK divisors, word length, slot length, and sample-rate selection. `wm5100_hw_params()` switches between `sysclk` and `asyncclk` domains via `aif_async[]`.
- `wm5100_set_sysclk()` / `wm5100_set_fll()`: clock-tree entry points from ASoC. `wm5100_set_sysclk()` validates limited supported input rates and maps them to “natural” audio rates; `wm5100_set_fll()` computes divisors with `fll_factors()`, programs FLL registers, enables runtime PM, and waits for lock by IRQ or polling.
- Large control/DAPM tables: `wm5100_snd_controls`, `wm5100_dapm_widgets`, `wm5100_dapm_routes` expose the codec’s mixers, EQ/DRC/LHPF blocks, AIFs, outputs, regulators, and supplies. Macro families like `WM5100_MIXER_ENUMS`, `WM5100_MIXER_WIDGETS`, and `WM5100_MIXER_ROUTES` generate the repetitive graph.
- Probe path: `wm5100_i2c_probe()` allocates state, initializes `regmap`, enables supplies, toggles LDO/reset GPIOs, checks device ID/revision, applies `wm5100_reva_patches` for rev A, applies pdata GPIO/input defaults, sets up IRQs/PM, then registers the ASoC component and three DAIs.

Dependencies and integration role:
- Depends heavily on kernel subsystems: `regmap`, `regulator`, `gpiod`, `pm_runtime`, `i2c`, `gpiochip`, and ALSA SoC core/DAPM.
- Register definitions, defaults, and helpers come from external headers `sound/wm5100.h` and local `"wm5100.h"`; this file assumes those provide all register addresses, masks, and regmap helpers.
- Exports `wm5100_detect()` so machine drivers can attach jack reporting and accessory detection to a `snd_soc_jack`.
- Registers three stereo DAIs (`wm5100-aif1/2/3`) with shared ops, integrating the codec into platform ASoC machine drivers.

Risks and notable quirks visible here:
- `wm5100_out_ev()` sets `out_ena[0]` for both `WM5100_CHANNEL_ENABLES_1` and `WM5100_OUTPUT_ENABLES_2`; `out_ena[1]` is never set there, which looks inconsistent with `wm5100_seq_notifier()` checking both slots.
- In `wm5100_probe()`, `if (i2c->irq) snd_soc_dapm_new_controls(...wm5100_dapm_widgets_noirq...)` appears inverted versus the comment saying POST event is for the no-IRQ case.
- `wm5100_set_sysclk()` OPCLK cases all write `WM5100_OPCLK_SEL_MASK` as `0`; likely incomplete or placeholder logic.
- `wm5100_hw_params()` async-rate error message has typo `"Invalid rate %dHzn"`.
- Some control register selections deserve scrutiny: `EQ3 Band 1 Volume` uses `WM5100_EQ1_1`, and one earlier `AIF3TX` mixer enum macro instantiation points at AIF1 registers; later control definitions use AIF3-specific registers, so generated objects may be inconsistent.
- Cleanup paths call `gpiod_set_value_cansleep()` on optional GPIO pointers without explicit NULL checks; GPIO descriptor helpers may tolerate NULL in practice only if guaranteed elsewhere.
- Sample-rate slot management is stateful and shared; failures or missing free paths elsewhere could exhaust three slots.

Study notes:
- Treat this file as two layers: control-plane plumbing (`probe`, PM, IRQ, GPIO, jack detect) and audio routing/clock programming (`set_fmt`, `hw_params`, DAPM tables).
- The DAPM graph is mostly macro-expanded boilerplate; understanding one mixer path (`*_MIXER_ENUMS` + `*_MIXER_WIDGETS` + `*_MIXER_ROUTES`) explains the rest.
- Clocking logic is constrained to a small set of MCLK/FLL frequencies and sample-rate families (44.1k vs 48k derived), so compatibility checks are strict and central to stream bring-up.
- Revision-specific patching is minimal and explicit: only rev A gets `wm5100_reva_patches`, mostly remapping AIF slot numbering registers.
