## `sources/bpf-next/sound/soc/codecs/wm9712.c`
- Purpose: ASoC codec driver for the AC97-based WM9712, exposing mixer controls, DAPM topology, stream DAIs, bias/power handling, and AC97/regmap setup.
- Important symbols/configuration: `struct wm9712_priv` stores `ac97`, fake headphone mixer state, a mutex, and optional `wm97xx_platform_data`. `wm9712_reg_defaults` and `wm9712_regmap_config` define 16-bit AC97 register caching with `REGCACHE_MAPLE`; `AC97_REC_GAIN` is treated as volatile. `wm9712_snd_ac97_controls`, `wm9712_dapm_widgets`, and `wm9712_audio_map` define the user controls and routing graph. `wm9712_dai[]` exposes `wm9712-hifi` and mono `wm9712-aux`.
- Dependencies: Linux ASoC core, AC97 bus helpers, regmap AC97 support, `wm97xx` MFD platform data.
- Integration role: Bridges platform device `wm9712-codec` into the ASoC component model. It can either reuse an MFD-provided `ac97`/`regmap` or allocate its own AC97 component when `CONFIG_SND_SOC_AC97_BUS` is enabled.
- Risks: The “fake” left/right headphone mixers (`wm9712_hp_mixer_put/get`) track routing in software because hardware shares one mute control; path state depends on this shadow state staying consistent. Resume relies on AC97 reset plus cache sync. Aux DAI only supports playback and returns `-ENODEV` otherwise.
- Study notes: Focus on the shadow headphone mixer logic, DAPM route construction, and the probe path split between shared-MFD and standalone AC97 registration.

## `sources/bpf-next/sound/soc/codecs/wm9713.c`
- Purpose: ASoC codec driver for WM9713/WM9714, extending the WM9712-style AC97 codec model with more routing, a voice DAI, PLL/clock programming, and richer register-map handling.
- Important symbols/configuration: `struct wm9713_priv` adds `pll_in`. `wm9713_reg_defaults`, `wm9713_readable_reg`, `wm9713_writeable_reg`, and `wm9713_regmap_config` define a stricter AC97 regmap. `pll_factors()` and `wm9713_set_pll()` compute/program fractional PLL divisors via `AC97_LINE1_LEVEL`. `wm9713_set_dai_clkdiv`, `wm9713_set_dai_fmt`, `wm9713_pcm_hw_params` configure the voice PCM interface. `wm9713_dai[]` exposes `hifi`, `aux`, and `voice`.
- Dependencies: Same ASoC/AC97/regmap stack as WM9712, plus local constants from `wm9713.h`.
- Integration role: Registers platform driver `wm9713-codec`; binds control/DAPM topology, playback/capture DAIs, suspend/resume behavior, and AC97 lifecycle. Replays PLL setup on resume if `pll_in` was active.
- Risks: PLL code assumes fixed 98.304 MHz output and writes multi-step fractional state; bad inputs can produce out-of-range `N` and only log warnings. The virtual headphone mixer state has the same software-shadow fragility as WM9712. `wm9713_soc_probe()` forcibly unmutes ADC bits with a comment noting this should move to a control.
- Study notes: The voice path is the main delta from WM9712: inspect `wm9713_voice_shutdown()`, `wm9713_set_dai_fmt()`, and the DAPM graph around `Voice DAC`/voice ADCs.

## `sources/bpf-next/sound/soc/codecs/wm9713.h`
- Purpose: Public constants for WM9713 clocking/divider control used by machine drivers and `wm9713.c`.
- Important symbols/configuration: Clock input selectors `WM9713_CLKA_PIN`/`WM9713_CLKB_PIN`; divider IDs such as `WM9713_PCMCLK_DIV`, `WM9713_HIFI_DIV`; helper macros `WM9713_PCMDIV(x)` and `WM9713_HIFIDIV(x)`; multiplier and mux bit encodings; voice BCLK divider encodings like `WM9713_PCMBCLK_DIV_8`.
- Dependencies: Consumed by `wm9713_set_dai_clkdiv()` and callers that pass divider IDs/bitfields.
- Integration role: ABI-like header between codec driver and users configuring the DAI clock tree.
- Risks: Macros encode raw register-field values, so wrong use silently writes incorrect bits. The file provides no validation helpers.
- Study notes: Match each macro to the `switch (div_id)` cases in `wm9713_set_dai_clkdiv()`.

## `sources/bpf-next/sound/soc/codecs/wm_adsp.c`
- Purpose: Shared Cirrus/Wolfson ADSP support library for ASoC codecs, covering firmware selection/loading, control export, power/run sequencing, compressed capture buffer handling, and fault/IRQ helpers.
- Important symbols/configuration: `wm_adsp_fw[]` is the core firmware table mapping firmware indices to filenames, compressed-stream direction, capabilities, and voice-trigger behavior. `wm_adsp_fw_get/put()` expose runtime firmware selection. `wm_adsp_request_firmware_files()` implements the filename search/fallback algorithm. `wm_adsp_control_add()` turns firmware coefficient controls into ALSA controls, with `wmfw_convert_flags()` switching large controls to TLV callbacks. `wm_adsp1_*`, `wm_adsp2_*`, and `wm_halo_*` wrap `cs_dsp` init/power/run flows. `wm_adsp_buffer_*` and `wm_adsp_compr_*` implement host-buffer discovery and compressed capture reads.
- Dependencies: `cs_dsp`/`wmfw` firmware infrastructure, ASoC control/DAPM APIs, compressed-audio core, workqueues, KUnit static stubs for testability.
- Integration role: This is a reusable backend used by codec drivers with embedded DSPs. It supplies exported symbols for init, event hooks, control plumbing, firmware lookup, compressed-stream ops, and error IRQ handlers.
- Risks: Many operations rely on `cs_dsp.pwr_lock` and asynchronous work (`boot_work`, control-creation work); sequencing bugs would be hard to diagnose. Firmware search has multiple fallback branches and optional/mandatory combinations. Host-buffer parsing supports both coeff-based and legacy layouts; version mismatches or missing host buffer pointers fail late at runtime.
- Study notes: Key reading order is `wm_adsp_fw[]` -> `wm_adsp_request_firmware_files()` -> `wm_adsp_power_up/run` -> `wm_adsp_buffer_init()` -> compressed stream ops. The KUnit-visible wrappers exist specifically to isolate firmware lookup behavior.

## `sources/bpf-next/sound/soc/codecs/wm_adsp.h`
- Purpose: Public interface for the shared ADSP support layer.
- Important symbols/configuration: `struct wm_adsp` embeds `struct cs_dsp` plus firmware naming fields, boot/control callbacks, preload/fatal state, and compressed-buffer lists. Macros `WM_ADSP1`, `WM_ADSP2_PRELOAD_SWITCH`, `WM_ADSP2`, and `WM_ADSP_FW_CONTROL` generate DAPM widgets and ALSA controls for codec drivers. Prototypes cover init, lifecycle, firmware selection, compressed-stream ops, control access, and KUnit-only helpers.
- Dependencies: Pulls in `cs_dsp`, `wmfw`, ASoC DAPM, and compressed-audio headers.
- Integration role: Shared contract used by codec drivers to embed one or more DSP instances and wire them into their component/DAPM definitions.
- Risks: `struct wm_adsp` is stateful and cross-cuts power, firmware, control, and buffer logic; misuse of flags like `wmfw_optional`, `bin_mandatory`, or `toggle_preload` changes runtime semantics materially.
- Study notes: The widget macros are central for understanding how codec-local DAPM graphs connect to the generic implementation in `wm_adsp.c`.

## `sources/bpf-next/sound/soc/codecs/wm_adsp_fw_find_test.c`
- Purpose: KUnit coverage for the firmware filename search/pick logic in `wm_adsp_request_firmware_files()`.
- Important symbols/configuration: `struct wm_adsp_fw_find_test_params` encodes a scenario: device qualifiers, optionality flags, expected selected files, expected search order, and optional simulated directory contents. Static stubs replace `wm_adsp_firmware_request` and `wm_adsp_release_firmware_files`. The large parameter arrays exercise full-search fallback order, system-name/ALSA-prefix qualification, normalization, and real pick behavior against a synthetic directory listing.
- Dependencies: KUnit device/test APIs, static stubs, exported KUnit hooks from `wm_adsp.h`.
- Integration role: Guards the most error-prone non-hardware logic in `wm_adsp.c`: filename construction, normalization, fallback order, and firmware/bin pairing rules.
- Risks: Tests are string-heavy and tightly coupled to exact search ordering; intentional algorithm refactors may require broad fixture updates. `bin_mandatory` is modeled in pick tests but the assertions here only verify requested filenames/results, not downstream power-up rejection.
- Study notes: This file is the best executable spec for `wm_adsp_request_firmware_files()`. The comments around unsupported/odd cases document current policy boundaries.

## `sources/bpf-next/sound/soc/codecs/wm_hubs.c`
- Purpose: Shared analogue-path support for WM8993/WM8994-family “hubs” codecs: controls, DAPM widgets/routes, DC-servo handling, headphone/speaker/lineout events, class-W behavior, and platform-data application.
- Important symbols/configuration: `wait_for_dc_servo()`, `enable_dc_servo()`, and `wm8993_put_dc_servo()` implement calibration and update flows. `wm_hubs_dcs_cache` caches DC-servo results keyed by HP output volume. `wm_hubs_update_class_w()` enables dynamic charge-pump behavior only for direct DAC-to-headphone digital paths. `analogue_snd_controls`, `analogue_dapm_widgets`, and route tables define the shared analog topology, with separate single-ended vs differential lineout route variants.
- Dependencies: WM8993/WM8994 register definitions, ASoC component/DAPM core, `wm_hubs.h` shared state.
- Integration role: Intended to be called from codec-specific drivers to add the common control set and routing, then to handle pdata-driven analog configuration and bias transitions.
- Risks: DC-servo sequencing is timing-sensitive and hardware-mode dependent (`dcs_done_irq`, `dcs_readback_mode`, `series_startup`). Cached calibration is only used in specific “DAC direct to HP” conditions. Platform-data handling mixes topology flags, delays, feedback enables, and MICBIAS threshold programming in one function.
- Study notes: Read around three axes: DC-servo lifecycle, class-W auto-selection, and how `wm_hubs_add_analogue_routes()` switches between diff/SE lineout route tables.

## `sources/bpf-next/sound/soc/codecs/wm_hubs.h`
- Purpose: Shared state and API declarations for the WM899x hubs analogue helper code.
- Important symbols/configuration: `struct wm_hubs_data` must be first in a codec private-data struct; it stores DC-servo tuning/config, cache/class-W hooks, micbias delays, lineout state flags, completion/IRQ state, and component pointer. Exports include control/route setup, pdata application, bias helpers, class-W update, and headphone mux controls.
- Dependencies: Linux completion/list/interrupt support and ASoC control types.
- Integration role: Defines the memory layout and helper API that codec drivers must adopt to use `wm_hubs.c`.
- Risks: The “must be first element” requirement is structural and easy to violate during refactors. Several booleans materially affect runtime analog sequencing.
- Study notes: Cross-check each field with its actual use in `wm_hubs.c`; many are only meaningful when a codec chooses certain hardware capabilities.

## `sources/bpf-next/sound/soc/codecs/wsa881x.c`
- Purpose: SoundWire ASoC codec driver for the Qualcomm WSA881x speaker amp, handling register defaults, runtime PM, SoundWire ports/streams, DAPM power-up sequencing, and user controls.
- Important symbols/configuration: Large register map split into digital/analog address spaces, with `wsa881x_defaults`, readable/volatile filters, and `wsa881x_regmap_config`. `struct wsa881x_priv` tracks regmap, SoundWire stream state, GPIO shutdown polarity workaround, active/prepared/enabled ports, and init status. `wsa881x_init()` applies rev-2.0 patches and hardware bring-up writes. `wsa881x_set_port/get_port()` expose logical enable switches for DAC/COMP/BOOST/VISENSE ports. `wsa881x_hw_params()` maps enabled ports into `sdw_stream_add_slave()`. `wsa881x_spkr_pa_event()` sequences OCP, gain select, and optional VISENSE front-end/ADC control.
- Dependencies: SoundWire core/types/register helpers, regmap over SDW, runtime PM, GPIO descriptors, ASoC component/DAPM/DAI APIs.
- Integration role: Registers as `wsa881x-codec` SoundWire slave, exports one playback DAI (`SPKR` at fixed 48 kHz/16-bit/mono), and uses runtime PM plus the `powerdown` GPIO to gate hardware access.
- Risks: The shutdown GPIO includes a compatibility inversion hack; behavior depends on DT polarity conventions and warns about outdated/unsupported configurations. PA gain changes are intentionally stepped with delays and depend on runtime PM being active. Stream setup only includes ports whose software switches are enabled, so routing and DAPM state can diverge if port control is misused.
- Study notes: The critical runtime path is `probe` -> `wsa881x_update_status`/`wsa881x_init` -> `hw_params`/SoundWire port setup -> DAPM `SPKR PGA` event sequencing -> runtime suspend/resume with regcache sync.
