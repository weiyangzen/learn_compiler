# Research: sources/bpf-next/sound/soc/codecs/wm_hubs.c

Source group: `group-004350-0256d4f36cc2`
Grouped report: `Docs/researches/groups/group-004350-0256d4f36cc2_research.md`

## `sources/bpf-next/sound/soc/codecs/wm_hubs.c`
- Purpose: Shared analogue-path support for WM8993/WM8994-family “hubs” codecs: controls, DAPM widgets/routes, DC-servo handling, headphone/speaker/lineout events, class-W behavior, and platform-data application.
- Important symbols/configuration: `wait_for_dc_servo()`, `enable_dc_servo()`, and `wm8993_put_dc_servo()` implement calibration and update flows. `wm_hubs_dcs_cache` caches DC-servo results keyed by HP output volume. `wm_hubs_update_class_w()` enables dynamic charge-pump behavior only for direct DAC-to-headphone digital paths. `analogue_snd_controls`, `analogue_dapm_widgets`, and route tables define the shared analog topology, with separate single-ended vs differential lineout route variants.
- Dependencies: WM8993/WM8994 register definitions, ASoC component/DAPM core, `wm_hubs.h` shared state.
- Integration role: Intended to be called from codec-specific drivers to add the common control set and routing, then to handle pdata-driven analog configuration and bias transitions.
- Risks: DC-servo sequencing is timing-sensitive and hardware-mode dependent (`dcs_done_irq`, `dcs_readback_mode`, `series_startup`). Cached calibration is only used in specific “DAC direct to HP” conditions. Platform-data handling mixes topology flags, delays, feedback enables, and MICBIAS threshold programming in one function.
- Study notes: Read around three axes: DC-servo lifecycle, class-W auto-selection, and how `wm_hubs_add_analogue_routes()` switches between diff/SE lineout route tables.
