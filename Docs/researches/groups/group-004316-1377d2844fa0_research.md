## `sources/bpf-next/sound/soc/codecs/rt5682s.c`
- Purpose: full ASoC codec driver for the Realtek `rt5682s` over I2C, covering power-up, regmap caching, DAPM topology, PLL/sysclk/ASRC control, jack/button detection, optional Common Clock Framework exposure, and device registration.
- Important symbols/config: `i2s_default_platform_data`, `patch_list`, `rt5682s_reg`, `rt5682s_regmap`, `rt5682s_soc_component_dev`, `rt5682s_dai[]`, `plla_table`/`pllb_table`, DT parsing in `rt5682s_parse_dt()`, and the public helper `rt5682s_sel_asrc_clk_src()`.
- Dependencies: Linux I2C/regmap/regulator/GPIO/clk APIs, ASoC component/DAPM/DAI/jack APIs, delayed work, and the internal register/bit definitions from [`rt5682s.h`](sources/bpf-next/sound/soc/codecs/rt5682s.h). Public platform-data fields come from the external `<sound/rt5682s.h>`.
- Integration role: exposes two DAIs (`rt5682s-aif1`, `rt5682s-aif2`), a large DAPM graph for ADC/DAC/DMIC/headphone paths, and optional `WCLK`/`BCLK` clocks for AIF1 when `CONFIG_COMMON_CLK` is enabled. Probe also sequences regulators, optional `ldo1_en` GPIO, calibration, DMIC pin muxing, and threaded IRQ hookup.
- Risks: much of the hardware behavior depends on opaque magic register sequences in `patch_list`, `rt5682s_calibrate()`, and jack/SAR flows; timing is encoded with fixed sleeps/usleeps; concurrency spans DAPM plus `calibrate_mutex`, `sar_mutex`, and `wclk_mutex`. Two visible format-setting asymmetries are worth checking: `rt5682s_hw_params()` uses `RT5682S_I2S2_DL_24` for AIF2 32-bit samples, and its 8-bit AIF1 path sets `len_1` with `RT5682S_I2S2_DL_8`, which looks typo-prone.
- Study notes: the file is easiest to read in slices: bring-up/regmap, jack/SAR state machine, DAPM graph, clock/PLL math, then I2C probe/remove/PM. The DAPM routes are the clearest map of intended signal flow.

## `sources/bpf-next/sound/soc/codecs/rt5682s.h`
- Purpose: private hardware description header for `rt5682s`, defining register addresses, bitfields, enums, driver-private state, and the exported ASRC selection prototype.
- Important symbols/config: hundreds of `RT5682S_*` register and field macros, clock/PLL enums (`RT5682S_SCLK_S_*`, `RT5682S_PLL_S_*`, `USE_PLL*`), format limits (`RT5682S_STEREO_RATES`, `RT5682S_FORMATS`), `struct pll_calc_map`, supply indices, and `struct rt5682s_priv`.
- Dependencies: includes the public codec header `<sound/rt5682s.h>` plus regulator/GPIO/CCF headers; `struct rt5682s_priv` embeds ASoC, regmap, regulator bulk data, delayed work, mutexes, and optional `clk_hw` objects.
- Integration role: this is the contract used by [`rt5682s.c`](sources/bpf-next/sound/soc/codecs/rt5682s.c) to encode all register writes and to store persistent codec state such as `sysclk`, `lrck[]`, `pll_*[]`, `jack_type`, and `wclk_enabled`.
- Risks: the header is dense and manually maintained; any datasheet mismatch will silently corrupt control programming. Public and private concerns are mixed, so stale macros or struct fields can linger unnoticed.
- Study notes: treat this as a register map companion, not standalone logic. When reading the `.c` file, look up only the macros actively touched by the current code path.

## `sources/bpf-next/sound/soc/codecs/rt700-sdw.c`
- Purpose: SoundWire transport/glue layer for RT700, providing regmap translation, slave property callbacks, bus clock configuration handoff, interrupt scheduling, PM integration, and driver probe/remove.
- Important symbols/config: `rt700_sdw_read()`/`rt700_sdw_write()`, `rt700_regmap`, `rt700_sdw_regmap`, `rt700_slave_ops`, `rt700_update_status()`, `rt700_read_prop()`, `rt700_bus_config()`, and the PM callbacks that cache/sync selected regmap regions.
- Dependencies: SoundWire core (`sdw_slave`, properties, stream lifecycle, interrupt/status callbacks), regmap, runtime/system PM, and codec-side helpers from [`rt700.c`](sources/bpf-next/sound/soc/codecs/rt700.c) plus defaults from [`rt700-sdw.h`](sources/bpf-next/sound/soc/codecs/rt700-sdw.h).
- Integration role: this file makes the SDW slave look like a normal register-backed codec by translating RT700’s HDA-style and private-index address spaces into SoundWire transactions, then hands control to `rt700_init()`/`rt700_io_init()`.
- Risks: the custom read path is subtle and unusual. In translated/indexed cases it performs preparatory writes before collecting `RT700_READ_HDA_*`, and some branches use the incoming `*val` during a read path, which is non-obvious and worth validating against regmap expectations. Resume only syncs two register regions, so cache coverage must stay aligned with actual writable ranges.
- Study notes: separate the file into two concepts: address translation/regmap emulation, then SoundWire lifecycle callbacks. The property bitmaps show the exposed data ports: sources on ports 2 and 4, sinks on 1 and 3.

## `sources/bpf-next/sound/soc/codecs/rt700-sdw.h`
- Purpose: regcache seed data for the RT700 SoundWire-facing regmap.
- Important symbols/config: `rt700_reg_defaults[]`, spanning low register pages, HDA verb windows, vendor/private regions, and several extended addresses such as `0x75201a` and `0x75206b`.
- Dependencies: consumed by `rt700_regmap` in [`rt700-sdw.c`](sources/bpf-next/sound/soc/codecs/rt700-sdw.c); format relies on `struct reg_default`.
- Integration role: allows the main regmap to use `REGCACHE_MAPLE` with known startup values before the device is fully initialized or after resume.
- Risks: the table is entirely magic-number driven. There is a visible duplicate entry for `0x7303`, which may be harmless but suggests hand-maintained data that deserves diff-based auditing.
- Study notes: compare this table with `rt700_io_init()` writes to see which defaults are immediately overridden versus relied on as cached baseline state.

## `sources/bpf-next/sound/soc/codecs/rt700.c`
- Purpose: core ASoC codec logic for RT700, including jack/button handling, mixer controls, DAPM graph, SoundWire PCM hookup, runtime power transitions, initial hardware programming, and clock format setup.
- Important symbols/config: private-index helpers `rt700_index_write/read()`, jack flows `rt700_headset_detect()` and delayed work handlers, amplifier control callbacks `rt700_set_amp_gain_get/put()`, mux callbacks, `soc_codec_dev_rt700`, `rt700_ops`, `rt700_dai[]`, `rt700_clock_config()`, `rt700_init()`, and `rt700_io_init()`.
- Dependencies: ASoC component/DAPM/DAI/jack APIs, SoundWire stream APIs (`sdw_stream_add_slave/remove_slave`), regmap, PM runtime, and register/verb constants from [`rt700.h`](sources/bpf-next/sound/soc/codecs/rt700.h).
- Integration role: exposes two DAIs (`rt700-aif1`, `rt700-aif2`) mapped to SoundWire data ports DP1/2 and DP3/4, sets HDA verb-based widget state, reports headset/button events to ALSA jack users, and performs the codec-specific init sequence once the slave is attached.
- Risks: mux selection dispatch is string-driven (`strstr` on control names), so control renames can break behavior silently. Gain programming retries readback but ignores `regmap_write()` return values in many paths. `rt700_jack_detect_handler()` drops work if the card is not instantiated instead of rescheduling, unlike some other codecs. `rt700_pcm_hw_params()` programs channel/width format fields but no visible sample-rate field beyond the fixed-rate comment.
- Study notes: the file uses HDA verbs over a SoundWire transport, so “register writes” are really command encodings. Read `rt700_io_init()` early; it reveals the bring-up model and the node IDs that matter.

## `sources/bpf-next/sound/soc/codecs/rt700.h`
- Purpose: shared RT700 constants and private state definition for both the SoundWire transport and the codec logic.
- Important symbols/config: `struct rt700_priv`, node IDs (`RT700_DAC_OUT1`, `RT700_HP_OUT`, etc.), private index/data windows, HDA verb encodings, composite macros like `RT700_SET_PIN_HP`, combo-jack status bits, amplifier direction/mute shifts, and the AIF enum.
- Dependencies: referenced by [`rt700.c`](sources/bpf-next/sound/soc/codecs/rt700.c) and [`rt700-sdw.c`](sources/bpf-next/sound/soc/codecs/rt700-sdw.c); assumes ASoC, SoundWire, regmap, and delayed work types are available through includers.
- Integration role: this header defines the ABI-like command vocabulary for the RT700 implementation: which node each widget uses, how verbs are assembled, and what driver state survives across PM and interrupt paths.
- Risks: there are visible stale-looking declarations: `extern const struct dev_pm_ops rt700_runtime_pm;` is not defined in the shown files, and `rt700_jack_detect()` is declared but not implemented here. That suggests header drift.
- Study notes: this header is the decoder ring for the verb-heavy `.c` file. The composite `RT700_SET_*` macros make the code much easier to follow than the raw numeric writes.

## `sources/bpf-next/sound/soc/codecs/rt711-sdca-sdw.c`
- Purpose: SoundWire SDCA transport/PM/interrupt layer for RT711 SDCA, with separate byte and multibyte regmaps, slave property setup, attach-time initialization trigger, and SDCA interrupt handling.
- Important symbols/config: readable/volatile predicates for normal and MBQ regmaps, `rt711_sdca_regmap`, `rt711_sdca_mbq_regmap`, `rt711_sdca_update_status()`, `rt711_sdca_read_prop()`, `rt711_sdca_interrupt_callback()`, and the PM callbacks that mask SDCA interrupts and resync caches.
- Dependencies: SoundWire SDCA helpers/macros, runtime/system PM, regmap, and unseen codec-side definitions from `rt711-sdca.h` plus defaults from [`rt711-sdca-sdw.h`](sources/bpf-next/sound/soc/codecs/rt711-sdca-sdw.h).
- Integration role: owns SDW/SDCA enumeration and interrupt semantics for RT711. It re-enables interrupt masks after reattach when a jack is active, schedules deferred jack detection on SDCA cascade interrupts, and hands actual codec init to `rt711_sdca_init()` / `rt711_sdca_io_init()`.
- Risks: interrupt handling is complex and lock-heavy by design: it cancels pending work, reads/clears multiple SDCA status registers, retries up to three times, and conditionally merges cached status. That is robust but difficult to reason about under suspend/resume races. Correctness also depends on external jack-work code not shown here.
- Study notes: unlike RT700, this driver uses two regmaps because SDCA controls mix byte and 16-bit MBQ accesses. The slave properties show one sink port and two source ports, plus active DP0 channel-prepare behavior.

## `sources/bpf-next/sound/soc/codecs/rt711-sdca-sdw.h`
- Purpose: regcache defaults for the RT711 SDCA byte regmap and MBQ regmap.
- Important symbols/config: `rt711_sdca_reg_defaults[]` for byte-addressed status/control space and `rt711_sdca_mbq_defaults[]` for vendor pages plus SDCA control values such as mute, volume, gain, and request-power-state defaults.
- Dependencies: consumed by the two regmap configs in [`rt711-sdca-sdw.c`](sources/bpf-next/sound/soc/codecs/rt711-sdca-sdw.c); address macros like `SDW_SDCA_CTL(...)` and entity IDs come from the unseen `rt711-sdca.h`.
- Integration role: provides cached reset-state expectations for both narrow and multibyte control paths, which matters for resume sync and for avoiding unnecessary bus traffic before full hardware init.
- Risks: all values are literal hardware defaults; correctness depends on the external SDCA entity/control definitions staying aligned. Because both vendor-private and SDCA-standard addresses appear here, review has to consider two address spaces at once.
- Study notes: the defaults reveal the logical control model: byte regmap for mute/state and interrupt-related space, MBQ regmap for 16-bit volumes/gains and vendor tuning blocks.
