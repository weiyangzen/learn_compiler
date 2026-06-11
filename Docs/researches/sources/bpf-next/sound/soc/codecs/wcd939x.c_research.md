# Research: sources/bpf-next/sound/soc/codecs/wcd939x.c

Source group: `group-004331-e3625faf9469`
Grouped report: `Docs/researches/groups/group-004331-e3625faf9469_research.md`

## `sources/bpf-next/sound/soc/codecs/wcd939x.c`
- Purpose: Qualcomm WCD9390/WCD9395 ASoC codec driver implementing the top-level codec component around paired RX/TX SoundWire slaves, analog RX/TX path control, MBHC headset detection, micbias management, IRQ plumbing, and optional USB-C analog-audio interaction.
- Core state lives in `struct wcd939x_priv`: SoundWire slave handles, regmap/component pointers, MBHC/class-H helpers, jack state, micbias refcounts, TX ADC modes, headphone mode, watchdog IRQ numbers, Type-C state, and a shared `status_mask` bitfield used by DAPM event paths.
- Important configuration/symbols: variant IDs (`CHIPID_WCD9390`, `CHIPID_WCD9395`), ADC/HPH mode enums, PCM capability masks, `wcd_mbhc_fields[]` register-field mapping, `wcd939x_irqs[]` plus `wcd939x_regmap_irq_chip`, and large DAPM/control tables (`wcd939x_snd_controls`, variant-specific controls, widgets, routes).
- RX integration role: DAPM event handlers such as `wcd939x_codec_enable_rxclk()`, `wcd939x_codec_hph[l/r]_dac_event()`, `wcd939x_codec_enable_hph[l/r]_pa()`, and `wcd939x_codec_enable_ear_pa()` sequence analog biasing, companders, class-H state transitions, watchdog IRQ enablement, and strict hardware delays.
- TX integration role: `wcd939x_codec_enable_dmic()`, `wcd939x_codec_enable_adc()`, `wcd939x_adc_enable_req()`, and `wcd939x_tx_swr_ctrl()` coordinate analog/digital clocking, per-channel ADC mode programming, SoundWire TX clock rate changes, and DMIC/AMIC muxing.
- SoundWire dependency surface: `wcd939x_connect_port()`, DAI ops (`*_hw_params`, `*_free`, `*_set_sdw_stream`), `wcd939x_bind()` master/slave component binding, device links, and `wcd939x_set_swr_port()` map ALSA controls onto SoundWire port/channel enable masks.
- MBHC/headset handling is substantial: micbias requests, moisture detection, button threshold programming, impedance measurement (`wcd939x_wcd_mbhc_calc_impedance()`), mono/stereo classification, and callbacks exported via `mbhc_cb` into the common `wcd_mbhc` framework.
- Platform/probe path: `wcd939x_probe()` allocates state, parses DT/regulators/GPIOs, optionally registers Type-C mux/switch endpoints, resets hardware, and registers as a component master; `wcd939x_soc_codec_probe()` later initializes regmap-backed codec state, watchdog IRQs, variant-specific controls, and MBHC.
- Risks: this file is timing- and ordering-sensitive; many paths rely on exact sleep windows and transient bit sequencing, so refactors can easily break pop suppression or boot sequencing. Shared state is spread across DAPM callbacks, IRQs, MBHC callbacks, and SoundWire helpers, making race analysis nontrivial.
- Study notes: trace execution from `wcd939x_probe()` -> `wcd939x_bind()` -> `snd_soc_register_component()` -> DAPM event handlers, and separately map how `wcd939x.h` register fields are consumed by `wcd_mbhc_fields[]`, IRQ setup, and SoundWire port/channel controls.
