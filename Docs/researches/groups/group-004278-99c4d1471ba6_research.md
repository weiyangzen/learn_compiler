## `sources/bpf-next/sound/soc/codecs/cs42l42-sdw.c`
- SoundWire transport layer for CS42L42: defines the SoundWire DAI, port map, bus callbacks, PM hooks, and probe/remove flow around the shared `cs42l42` core.
- Key symbols: `cs42l42_sdw_dai_ops`, `cs42l42_sdw_read/_write` for regmap-over-SoundWire with delayed-read handling, `cs42l42_sdw_update_status` for ATTACH/UNATTACH sequencing, `cs42l42_sdw_bus_config` for `sclk` tracking, and `cs42l42_sdw_probe` which clones the shared regmap/component configs and switches regmap to 16-bit addresses with `CS42L42_SDW_ADDR_OFFSET`.
- Dependencies/integration: relies heavily on `cs42l42.c` exports (`cs42l42_init`, `cs42l42_common_probe`, `cs42l42_pll_config`, `cs42l42_src_config`, suspend/resume helpers) and Linux SoundWire helpers such as `sdw_stream_add_slave`, `snd_sdw_params_to_config`, `read_poll_timeout`.
- Risks/study notes: many `regmap_*` writes ignore return codes; `cs42l42_sdw_handle_unattach()` only returns `0`/`<0`, so the `ret > 0` debounce branch in runtime resume is currently unreachable from visible code; SoundWire stale-attach handling depends on reset GPIO plus `sdw_waiting_first_unattach`, which is the critical path to understand for enumeration bugs.

## `sources/bpf-next/sound/soc/codecs/cs42l42.c`
- Shared CS42L42 codec core: regmap description, ALSA controls/DAPM graph, PLL/SRC/ASP clocking, mute/stream transitions, jack/headset detection, IRQ thread, suspend/resume, and common probe/remove used by bus-specific frontends.
- Important symbols: `cs42l42_reg_defaults`, `cs42l42_readable_register`, `cs42l42_regmap`, `pll_ratio_table`, `cs42l42_pll_config`, `cs42l42_src_config`, `cs42l42_mute_stream`, `cs42l42_irq_thread`, `cs42l42_common_probe`, `cs42l42_init`. Headset logic is split across `*_hs_type_detect`, button handling, and interrupt mask setup.
- Dependencies/integration: exports most reusable pieces under namespace `SND_SOC_CS42L42_CORE`; consumes DT/firmware properties such as `cirrus,ts-*`, `cirrus,bias-lvls`, `cirrus,hs-bias-*`; integrates with regulators, reset GPIO, regcache, runtime PM, and optional SoundWire-specific behavior via `sdw_peripheral`.
- Risks/study notes: PLL/sample-rate configuration is table-driven and rejects active-stream reconfiguration; stream mute/unmute also performs clock-source switching, so it is central to glitch/debug work. Large parts of init/jack code ignore regmap return values, and the IRQ thread combines status reads, jack reporting, and bias/button sequencing, making it a likely hotspot for race or resume issues.

## `sources/bpf-next/sound/soc/codecs/cs42l42.h`
- Internal shared header for the CS42L42 family drivers.
- Key content: `struct cs42l42_private` holds regmap/device/regulator/reset state, SoundWire pointer, clocking state (`sclk`, `sample_rate`, `pll_config`, `stream_use`), jack-detect configuration, and PM/IRQ flags (`suspended`, `sdw_waiting_first_unattach`, `init_done`).
- Integration role: declares the exported core helpers and shared objects (`cs42l42_regmap`, `cs42l42_soc_component`, `cs42l42_dai`) used by the SoundWire and likely other bus frontends.
- Study notes: this struct is the state bridge between transport-specific files and the codec core; fields like `stream_use`, `plug_state`, and `sdw_waiting_first_unattach` explain many control-flow decisions in the `.c` files.

## `sources/bpf-next/sound/soc/codecs/cs42l43-jack.c`
- Dedicated CS42L43 jack/accessory-detect implementation: firmware-property parsing, headset bias control, type/load/button detection, delayed work, IRQ handlers, and a user-visible jack override control.
- Important symbols: `cs42l43_set_jack`, `cs42l43_find_index`, `cs42l43_start/stop_hs_bias`, `cs42l43_start/stop_button_detect`, `cs42l43_run_type_detect`, `cs42l43_run_load_detect`, `cs42l43_tip_sense_work`, `cs42l43_jack_put`, plus the `cs42l43_jack_override_modes` table.
- Dependencies/integration: uses `struct cs42l43_codec` from `cs42l43.h`, the MFD core regmap/register definitions, runtime PM, delayed workqueues, DAPM mutex protection during load-detect reconfiguration, and ALSA jack reporting.
- Risks/study notes: detection paths are asynchronous and stateful (`jack_lock`, completions, `jack_present`, `button_detect_running`); many low-level register writes do not check errors. The override control reprograms switch matrices directly and bypasses auto-detect, so it is a useful entry point for studying manual routing/debug behavior.

## `sources/bpf-next/sound/soc/codecs/cs42l43-sdw.c`
- Minimal SoundWire helper module for CS42L43 DAIs.
- Key symbols: `cs42l43_sdw_add_peripheral`, `cs42l43_sdw_remove_peripheral`, `cs42l43_sdw_set_stream`; it converts PCM params into SoundWire stream/port config and binds the codec’s parent `sdw_slave` to ALSA streams.
- Dependencies/integration: used by the main codec driver’s `cs42l43_sdw_ops`; requires `priv->dev->parent` to be the SoundWire device and depends on ALSA SoundWire helper APIs.
- Risks/study notes: intentionally thin wrapper; failures here mostly surface as missing/bad `sdw_stream` setup or wrong DAI `id` to port mapping.

## `sources/bpf-next/sound/soc/codecs/cs42l43.c`
- Main CS42L43 codec component/DAI driver: defines DAIs for ASP and SoundWire ports, very large DAPM/control graph for variant A/B, PLL enable/disable sequencing, IRQ registration, PM behavior, and component probe/remove.
- Important symbols: macro-generated mux/mixer infrastructure, `cs42l43_dais`, `cs42l43_component_drv`, `cs42l43_irqs`, `cs42l43_enable_pll`/`disable_pll`, `cs42l43_asp_hw_params`, `cs42l43_asp_set_fmt`, `cs42l43_component_probe`, and DAPM event handlers for EQ, speakers, headphone, ADC/mics.
- Dependencies/integration: builds on the MFD core’s regmap/variant/IRQ domain, uses jack helpers from `cs42l43-jack.c`, optional SoundWire helpers from `cs42l43-sdw.c`, and registers as a platform driver rather than owning the hardware directly.
- Risks/study notes: variant split is substantial (`CS42L43_DEVID_VAL` vs `CS42L43B_DEVID_VAL`) and affects DAIs, routes, and controls. `cs42l43_set_sample_rate()` has an explicit `FIXME` and only programs `CS42L43_SAMPLE_RATE1`, so multi-rate or per-path rate work deserves scrutiny. PLL changes are lock-protected and sensitive to SoundWire read restrictions during source switching.

## `sources/bpf-next/sound/soc/codecs/cs42l43.h`
- Internal state header for the CS42L43 codec driver.
- Key content: `struct cs42l43_codec` stores DAI slot maps, EQ cache, PLL/reference-clock state, ADC/HP enable shadows, completions for PLL/power/load/type detect, jack/button/load-detect state, shutter IRQ bookkeeping, and optional MCLK handle.
- Integration role: declares the jack and SoundWire helper interfaces and provides compile-time stubs when `CONFIG_SND_SOC_CS42L43_SDW` is unavailable.
- Study notes: this header is the map for cross-file coordination; fields like `dom`, `shutter_irqs`, `hp_ilimit_count`, `jack_override`, and `constraint` explain most nontrivial control paths in `cs42l43.c` and `cs42l43-jack.c`.

## `sources/bpf-next/sound/soc/codecs/cs42l51-i2c.c`
- I2C transport wrapper for the CS42L51 codec.
- Key symbols: `cs42l51_i2c_probe` clones `cs42l51_regmap` and calls shared `cs42l51_probe`, `cs42l51_i2c_remove` calls shared remove, and PM hooks forward to shared suspend/resume.
- Dependencies/integration: binds via I2C ID and OF compatible `"cirrus,cs42l51"`, using `devm_regmap_init_i2c` and the core implementation in `cs42l51.c`.
- Study notes: this file is intentionally small; nearly all behavior lives in the shared codec core.

## `sources/bpf-next/sound/soc/codecs/cs42l51.c`
- Full CS42L51 codec implementation: controls, DAPM graph, clock/mode negotiation, regmap access policy, probe/remove, and simple cache-based suspend/resume.
- Important symbols: `struct cs42l51_private`, `cs42l51_snd_controls`, `cs42l51_dapm_widgets/routes`, `slave_ratios`/`slave_auto_ratios`/`master_ratios`, `cs42l51_hw_params`, `cs42l51_dai_ops`, `cs42l51_regmap`, and shared lifecycle helpers `cs42l51_probe/remove/suspend/resume`.
- Dependencies/integration: uses optional `MCLK`, regulators, optional reset GPIO, regmap maple cache, and ALSA component/DAI APIs. DAI mode is configured through `set_fmt` and `set_sysclk`, then validated in `hw_params` against explicit MCLK/LRCK ratio tables.
- Risks/study notes: only I2C transport is supported here, master mode is limited, and invalid MCLK/sample-rate ratios fail hard. The driver uses direct register writes during power sequencing and mute control, so clock/reset polarity and regulator behavior are the main integration concerns.

## `sources/bpf-next/sound/soc/codecs/cs42l51.h`
- Public internal header for CS42L51 register definitions and shared core entry points.
- Key content: bus-independent API (`cs42l51_probe/remove/suspend/resume`, `cs42l51_regmap`) plus a full register/bitfield map for power, interface, ADC/DAC, mixer, limiter/ALC, status, and charge-frequency registers.
- Integration role: consumed by both the I2C wrapper and the codec core; the macros encode almost all hardware programming performed in `cs42l51.c`.
- Study notes: the ratio/mode code in `cs42l51.c` is easier to follow with these bitfield macros in view, especially `CS42L51_MIC_POWER_CTL_*` and `CS42L51_INTF_CTL_*`.
