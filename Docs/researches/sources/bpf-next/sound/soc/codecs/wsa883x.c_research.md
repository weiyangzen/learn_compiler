# Research: sources/bpf-next/sound/soc/codecs/wsa883x.c

Source group: `group-004351-7abb84abb872`
Grouped report: `Docs/researches/groups/group-004351-7abb84abb872_research.md`

## `sources/bpf-next/sound/soc/codecs/wsa883x.c`
Purpose: SoundWire ASoC codec driver for Qualcomm WSA883x speaker amplifier devices. It models a single playback DAI (`SPKR`), exposes mixer controls and DAPM speaker power events, initializes a large regmap-backed register space, and offers a hwmon temperature sensor path tied to speaker-protection logic.

Important symbols/configuration: `struct wsa883x_priv` holds regmap, SoundWire stream state, per-port enable/prepared bits, device mode, compensation offset, runtime power/temperature state, and reset/regulator handles. The file defines the whole register ABI in macros, `wsa883x_defaults` regcache defaults, `reg_init` post-reset tuning, and `wsa883x_regmap_config` with 32-bit register addresses and maple cache. Runtime behavior pivots on `wsa883x_init()`, `wsa883x_spkr_event()`, `wsa883x_hw_params()`, `wsa883x_digital_mute()`, and `wsa883x_get_temp()`.

Dependencies/integration: Depends on SoundWire slave registration, ASoC component/DAI APIs, regmap-over-SoundWire, runtime PM, regulator/reset/GPIO frameworks, and optional hwmon. Probe wires SoundWire sink port properties, reads optional `qcom,port-mapping`, deasserts reset/powerdown, creates regmap, registers hwmon, and registers the codec component. The DAI only supports playback, PDM SoundWire RX streams, 1 channel, and rates up to 352.8 kHz even though `WSA883X_RATES` also lists 384 kHz.

Risks: `wsa883x_init()` ignores the return value of `regmap_multi_reg_write()`, so failed hardware programming would still mark `hw_init = true`. Mode/port/comp-offset controls mutate cached software state and are only pushed on later events, so user control changes do not immediately touch hardware. Temperature reads intentionally ignore most intermediate regmap errors and rely on plausibility thresholds; that is pragmatic but can hide transport issues. `wsa883x_update_status()` only initializes when `slave->dev_num > 0`, so attach sequencing matters.

Study notes: Useful entry points are the probe path, SoundWire `update_status`, and `SND_SOC_DAPM_POST_PMU/PRE_PMD` handling. The device-mode switch mainly changes `CDC_PATH_MODE`, PWM frequency, and DRE delay. Port enable controls are software gates that decide which SoundWire ports are included in `sdw_stream_add_slave()` and whether compander offset is applied.
