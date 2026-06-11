## `sources/bpf-next/sound/soc/codecs/rt715-sdca.c`
- Purpose: RT715 SDCA-era ASoC codec implementation for capture-only SoundWire paths. It defines ALSA controls, DAPM graph, DAIs, stream setup, and device/runtime init.
- Important symbols: `rt715_sdca_index_{read,write,update_bits}()` access vendor indexed MBQ registers via `(nid << 20) | reg`; `rt715_sdca_vol_gain()`, `rt715_sdca_boost_gain()`, and `rt715_sdca_get_gain()` convert ALSA control values to SDCA register encodings; `rt715_sdca_*_put/get()` handlers cover 2/4/8-channel gain and mute control families.
- Configuration/data model: mixer controls are declared with SDCA register macros such as `SDW_SDCA_CTL(...)`; DAPM routes map analog inputs through `ADC 22/23/24/25 Mux` to `DP4TX` and `DP6TX`; `pcm_hw_params()` selects SoundWire port `6` for `RT715_AIF1` and `4` for `RT715_AIF2`, then programs SDCA sample-frequency indices.
- Dependencies: Linux `regmap`, ASoC control/DAPM APIs, SoundWire stream APIs, and constants from `rt715-sdca.h`. It uses two register spaces: `regmap` for standard SDCA controls and `mbq_regmap` for 16-bit vendor/private controls.
- Integration role: registered by `rt715_sdca_init()` as an ASoC component/DAI pair; `rt715_sdca_io_init()` performs hardware-side first attach programming and is expected to be called from the SoundWire transport driver.
- Risks: mux dispatch depends on `strstr()` over control names; many preset/event writes ignore return codes; cached `kctl_*_orig` arrays track userspace values rather than confirmed hardware state; supported rates in `pcm_hw_params()` are broader than DAI-advertised `RT715_STEREO_RATES`, so integration must rely on the DAI constraint layer.
- Study notes: compare this file with `rt715.c` to see the migration from HDA-verb programming to SDCA entity/control programming; track `hw_init` vs `first_hw_init` because power-management behavior depends on both.

## `sources/bpf-next/sound/soc/codecs/rt715-sdca.h`
- Purpose: shared definitions for the RT715 SDCA codec path.
- Important symbols: `struct rt715_sdca_priv` holds both regmaps, slave pointer, PM/init flags, and per-control cached values; `struct rt715_sdca_kcontrol_private` carries `reg_base/count/max/shift/invert` for custom ALSA controls.
- Configuration surface: the header defines vendor NIDs, indexed-register offsets, SDCA function/entity/control/channel IDs, dB step size (`RT715_SDCA_DB_STEP`), and AIF IDs.
- Dependencies: used by both the SDCA codec implementation and its bus/transport-side initialization code.
- Integration role: it is the contract that ties SDCA control addressing (`SDW_SDCA_CTL`) to RT715-specific entity/control IDs.
- Risks: the constant set is dense and mixes vendor NID/index space with SDCA entity IDs, so caller confusion between `regmap` and `mbq_regmap` accesses is easy.
- Study notes: `hw_sdw_ver` is stored in the private struct, but visible code only records it during init; version-specific behavior currently happens through runtime register reads instead.

## `sources/bpf-next/sound/soc/codecs/rt715-sdw.c`
- Purpose: SoundWire transport/regmap driver for the non-SDCA RT715 path. It translates HDA-style and indexed accesses onto the low-level SoundWire register window, exposes slave properties, and manages suspend/resume sync.
- Important symbols: `rt715_sdw_read()` and `rt715_sdw_write()` decode register classes by address range/mask and issue the required multi-step SDW transactions; `rt715_regmap` uses those hooks as a 24-bit-register/32-bit-value regmap; `rt715_slave_ops` wires `read_prop`, `update_status`, and `bus_config`.
- Configuration/data model: `read_prop()` advertises source ports `4` and `6`; `bus_config()` caches bus params and calls `rt715_clock_config()`; PM resume syncs cached regions `0x3000..0x8fff` and `0x752039`.
- Dependencies: `rt715.h` for legacy register macros, `rt715-sdw.h` for defaults, SoundWire core, regmap, and the component-side `rt715_init()/rt715_io_init()`.
- Integration role: `rt715_sdw_probe()` creates both the raw SDW regmap and the translated logical regmap, then hands control to `rt715_init()` in the codec file.
- Risks: the address-decoding logic is highly table/mask driven; a wrong mask branch can silently talk to the wrong transport sequence. `rt715_sdw_read()` writes bytes derived from incoming `*val` before reading response data in some paths, which makes the helper sensitive to caller expectations and hard to reason about.
- Study notes: this file is the transport glue for the older verb-based RT715 codec; compare with `rt715-sdca.c` to separate transport concerns from codec-control logic.

## `sources/bpf-next/sound/soc/codecs/rt715-sdw.h`
- Purpose: regcache defaults for the RT715 SoundWire transport/regmap layer.
- Important symbols: `rt715_reg_defaults[]` seeds hundreds of default values spanning SDW core registers, HDA verb windows, pin defaults, stream formats, and vendor/indexed locations such as `0x752039`.
- Dependencies: consumed by `rt715_regmap` in `rt715-sdw.c`.
- Integration role: allows `REGCACHE_MAPLE` caching to restore logical codec state across suspend/reattach.
- Risks: these defaults are effectively ABI for cache replay; if silicon revisions differ, stale defaults can desynchronize cache and hardware.
- Study notes: the defaults include both narrow SDW registers and logical HDA/verb-visible locations because the logical regmap abstracts multiple transport encodings behind one cache.

## `sources/bpf-next/sound/soc/codecs/rt715.c`
- Purpose: legacy RT715 codec implementation using HDA verb-style programming over SoundWire. It defines ALSA controls, muxes, DAPM graph, DAI ops, clock setup, and first-attach initialization.
- Important symbols: `rt715_index_*()` helpers build legacy private-index addresses; `rt715_reset()` clears hidden registers; `rt715_get_gain()` and `rt715_set_amp_gain_*()` manage per-channel amplifier gain/mute with readback retries; `rt715_set_main_*()` exposes 8-channel aggregate capture controls.
- Configuration/data model: muxes use `RT715_VERB_SET_CONNECT_SEL`; `set_bias_level()` moves codec power between `AC_PWRST_D0` and `AC_PWRST_D3`; `pcm_hw_params()` selects SoundWire input mapping and programs format registers (`*_FORMAT_H`) based on sample rate, channel count, and width.
- Dependencies: ALSA ASoC core, SoundWire stream helpers, HDA verb constants from `rt715.h`, and the custom translated regmap created by `rt715-sdw.c`.
- Integration role: `rt715_init()` registers the component/DAIs and enables PM; `rt715_io_init()` does the first hardware reset, pin configuration, stream ID setup, and capture mute defaults after attach.
- Risks: many programming sequences ignore `regmap_write()` failures; retry loops stop after three attempts without surfacing mismatch unless the underlying writes fail; only `44.1/48 kHz` are accepted by DAI constraints even though the file contains broader clock-related constants.
- Study notes: this is the pre-SDCA RT715 control model. The clearest contrast with `rt715-sdca.c` is that the older path speaks in verbs and NIDs rather than SDCA functions/entities.

## `sources/bpf-next/sound/soc/codecs/rt715.h`
- Purpose: shared legacy RT715 register/verb definitions and private state.
- Important symbols: `struct rt715_priv` stores regmaps, SoundWire params, PM/init flags, and cached control values; the header defines HDA verb opcodes, private index/data windows, stream/pin/gain macros, and AIF enums.
- Configuration surface: macros such as `RT715_SET_GAIN_*`, `RT715_SET_STREAMID_*`, and `RT715_SET_DMIC*_CONFIG_DEFAULT*` are used throughout `rt715.c` to compose logical codec writes.
- Dependencies: included by both the codec implementation and the SoundWire transport shim.
- Integration role: it is the register ABI between `rt715.c` logic and `rt715-sdw.c` transport translation.
- Risks: several constants encode overlapping concepts with minimal type separation, so using the wrong macro class can still compile but generate a wrong logical address.
- Study notes: `RT715_POWER_UP_DELAY_MS` and the `DIR_IN/OUT` shift constants are behaviorally important because control handlers rely on them to preserve mute bits and power sequencing.

## `sources/bpf-next/sound/soc/codecs/rt721-sdca-sdw.c`
- Purpose: SoundWire bus driver for RT721 SDCA codecs. It creates the normal and MBQ regmaps, declares port/lane capabilities, handles SDCA interrupts, and manages PM/regcache sync.
- Important symbols: readable/volatile helpers for both 8-bit `regmap` and 16-bit `mbq_regmap`; `rt721_sdca_update_status()` re-enables SDCA interrupt masks on reattach and triggers `rt721_sdca_io_init()`; `rt721_sdca_interrupt_callback()` clears cascade/SCP SDCA interrupt state and schedules jack detection work.
- Configuration/data model: `read_prop()` advertises source ports `2` and `6`, sink ports `1` and `3`, full DPNs, lane control support, wake capability, and `clk_stop_timeout = 1380`.
- Dependencies: `rt721-sdca.h`, `rt721-sdca-sdw.h`, `rt-sdw-common.h`, SoundWire core APIs, regmap, runtime PM.
- Integration role: `rt721_sdca_sdw_probe()` builds both regmaps and then calls `rt721_sdca_init()` in the codec file; suspend/resume toggles cache-only mode and syncs both caches on reattach.
- Risks: the readable/volatile address allowlists are large and hand-maintained; interrupt handling merges delayed-work cancellation state into `scp_sdca_stat2` in a narrow way; no explicit bus-config callback means per-stream format/rate programming is deferred entirely to codec `hw_params()`.
- Study notes: unlike RT715 transport, RT721 uses native SDCA register spaces directly and separates standard-byte vs MBQ-word regmaps.

## `sources/bpf-next/sound/soc/codecs/rt721-sdca-sdw.h`
- Purpose: cache defaults for RT721 SDCA transport register spaces.
- Important symbols: `rt721_sdca_reg_defaults[]` covers 8-bit SDCA controls and SCP-visible state; `rt721_sdca_mbq_defaults[]` covers 16-bit MBQ/vendor tuning values, channel gains, and default FU volumes.
- Configuration surface: default sample-frequency indices are `0x09` (48 kHz) for jack, mic-array, and amp converter entities; most FU mute controls start muted.
- Dependencies: consumed by the two regmap configs in `rt721-sdca-sdw.c`.
- Integration role: supplies baseline state for `REGCACHE_MAPLE` synchronization after suspend or reattach.
- Risks: many defaults are opaque silicon tuning words; visible codec init later overrides a significant subset, so cache correctness depends on those overrides being replayed in the right order.
- Study notes: the split between 8-bit SDCA controls and 16-bit MBQ defaults mirrors the split between `regmap` and `mbq_regmap` in the main codec file.

## `sources/bpf-next/sound/soc/codecs/rt721-sdca.c`
- Purpose: main RT721 SDCA codec driver implementing playback/capture controls, jack/button handling, DAPM power sequencing, stream setup, and first-attach preset programming.
- Important symbols: delayed-work handlers `rt721_sdca_jack_detect_handler()` and `rt721_sdca_btn_check_handler()` report headset/button events; preset helpers `rt721_sdca_dmic_preset()`, `rt721_sdca_amp_preset()`, and `rt721_sdca_jack_preset()` issue vendor MBQ tuning; `rt721_sdca_set_gain_*()` and `rt721_sdca_dmic_set_gain_*()` translate ALSA values into SDCA/MBQ gain encodings; `rt721_sdca_set_fu1e_capture_ctl()` and `rt721_sdca_set_fu0f_capture_ctl()` merge DAPM mute with mixer mute.
- Configuration/data model: DAPM exposes headphone, speaker, headset mic, and 4-channel DMIC paths; AIF1 is bidirectional for HP/headset mic, AIF2 is speaker playback, AIF3 is DMIC capture; `pcm_hw_params()` maps those to SoundWire ports `1/2/3/6` and programs SDCA sample-frequency entities.
- Dependencies: `rt721-sdca.h`, `rt-sdw-common.h` helpers/macros, SoundWire stream APIs, ASoC controls/DAPM, regmap, runtime PM.
- Integration role: `rt721_sdca_init()` allocates state, initializes mutexes/workqueues, seeds mute defaults, and registers the component/DAIs; `rt721_sdca_io_init()` enables PM on first attach, runs all presets, and marks caches dirty on later reattach.
- Risks: many preset register writes do not check errors; several behaviors key off `strstr()` on control names (`FU1E Capture Volume`, `FU0F Capture Volume`, mux names), which is fragile under renaming; button recheck work can keep rescheduling while a button remains asserted.
- Study notes: this file cleanly separates standard SDCA control writes (`regmap`) from private 16-bit tuning writes (`mbq_regmap`); understanding that split is essential before changing controls or init sequences.

## `sources/bpf-next/sound/soc/codecs/rt721-sdca.h`
- Purpose: RT721 SDCA shared types and hardware map.
- Important symbols: `struct rt721_sdca_priv` stores both regmaps, component/slave pointers, PM/init flags, interrupt bookkeeping, jack work items, and mute state for FU0F/FU1E; `struct rt721_sdca_dmic_kctrl_priv` carries per-control metadata for multichannel DMIC controls.
- Configuration surface: defines vendor NIDs/index registers, SDCA entities/controls/channels, HID buffer addresses, sample-rate indices from `8 kHz` through `768 kHz`, and AIF IDs.
- Dependencies: shared by both RT721 codec and bus files.
- Integration role: provides the device-specific entity/control IDs consumed by `SDW_SDCA_CTL(...)` calls throughout the driver.
- Risks: `jd_src` is populated from device properties but is not used in visible control flow; the large constant set mixes analog vendor blocks and SDCA entities, so readability depends on cross-referencing call sites.
- Study notes: the presence of both `FUNC_NUM_*` and many `RT721_*_ENT_*` identifiers reflects the SDCA model: function number selects the SDCA function, entity/control IDs select the endpoint within that function.

## `sources/bpf-next/sound/soc/codecs/rt722-sdca-sdw.c`
- Purpose: SoundWire transport/bus driver for RT722 SDCA. It defines mixed-byte-width register sizing, regmap setup, slave properties, interrupt handling, and PM flow.
- Important symbols: `rt722_sdca_mbq_size()` classifies every exposed register as 1-byte, 2-byte, or unsupported; `rt722_mbq_config` feeds that into `devm_regmap_init_sdw_mbq_cfg()`; `rt722_sdca_interrupt_callback()` clears SCP/DP0 SDCA interrupt state under `disable_irq_lock`.
- Configuration/data model: `read_prop()` advertises the same logical ports as RT721 (`1/3` sink, `2/6` source), enables lane control support, and uses `clk_stop_timeout = 900`; there is only one logical regmap because width selection is per-register.
- Dependencies: `rt722-sdca.h`, `rt722-sdca-sdw.h`, SoundWire core, regmap, runtime PM.
- Integration role: `rt722_sdca_sdw_probe()` builds the MBQ-aware regmap and calls `rt722_sdca_init()` in the codec file; resume re-enables interrupt masks if system suspend had disabled them.
- Risks: `rt722_sdca_mbq_size()` is effectively the access ABI for every register; adding a new register without updating it will make that register unreadable/unwritable. The interrupt-clear loop retries only three times before warning.
- Study notes: compared with RT721, RT722 collapses standard and vendor accesses into one MBQ-aware regmap instead of two separate regmaps.

## `sources/bpf-next/sound/soc/codecs/rt722-sdca-sdw.h`
- Purpose: regcache defaults for the RT722 SDCA mixed-width regmap.
- Important symbols: `rt722_sdca_reg_defaults[]` seeds SDCA FU mute/volume controls, PDE requested power states, sample-frequency indices, and several vendor float/tuning registers.
- Configuration surface: defaults start most paths muted, set converter sample-frequency indices to `0x09` (48 kHz), and preload vendor control words like `0x200003c`, `0x6100000`, and `0x6100055`.
- Dependencies: consumed by `rt722_sdca_regmap` in the SoundWire transport file.
- Integration role: baseline cache state for reattach/resume replay.
- Risks: visible codec init later branches on `hw_vid` and function-status bits, so these defaults are not sufficient by themselves to describe final runtime state.
- Study notes: because the RT722 regmap mixes 8-bit and 16-bit accesses, these defaults also rely on the size classifier in `rt722_sdca_mbq_size()` being correct.

## `sources/bpf-next/sound/soc/codecs/rt722-sdca.c`
- Purpose: main RT722 SDCA codec implementation for headphone, speaker, headset mic, and DMIC paths, plus jack/button handling and first-attach vendor initialization.
- Important symbols: `RT722_NID_ADDR()` and `rt722_sdca_index_{read,write,update_bits}()` provide vendor-indexed access; `rt722_sdca_button_detect()` and `rt722_sdca_headset_detect()` implement HID/jack state decoding; `rt722_sdca_dmic_preset()`, `rt722_sdca_amp_preset()`, and `rt722_sdca_jack_preset()` gate initialization on `FUNCTION_NEEDS_INITIALIZATION`; `rt722_pde_transition_delay()` polls `ACTUAL_POWER_STATE` after DAPM power-state requests.
- Configuration/data model: controls mirror RT721 conceptually but use local helper macros; DAPM routes AIF1 to HP/headset mic, AIF2 to speaker, and AIF3 to DMIC capture; `pcm_hw_params()` selects ports `1/2/3/6` and supports `44.1/48/96/192 kHz`.
- Dependencies: `rt722-sdca.h`, ALSA ASoC, SoundWire stream APIs, regmap, runtime PM.
- Integration role: `rt722_sdca_init()` allocates state, initializes work/mutexes, and registers the component/DAIs; `rt722_sdca_io_init()` reads `hw_vid`, enables PM on first attach, runs function-specific presets, and marks the cache dirty on later reattach.
- Risks: preset/calibration code is lengthy and mostly unchecked for write failures; `rt722_pde_transition_delay()` can busy-wait for up to about 1 second per transition; control behavior again depends on `strstr()` of control names for gain-mode selection. The header declares `rt722_sdca_jack_detect()` but no implementation is visible here.
- Study notes: RT722 adds function-status-based lazy initialization and hardware-version branching (`RT722_VA`/`RT722_VB`), so behavior depends not just on first attach but on function status bits reported by hardware.

## `sources/bpf-next/sound/soc/codecs/rt722-sdca.h`
- Purpose: RT722 SDCA shared state and hardware definitions.
- Important symbols: `struct rt722_sdca_priv` stores component/slave pointers, PM/init flags, interrupt/jack bookkeeping, DMIC/headset mute state, and `hw_vid`; `struct rt722_sdca_dmic_kctrl_priv` describes DMIC multichannel controls.
- Configuration surface: defines vendor NIDs, indexed register offsets, SDCA entities/controls/channels, sample-rate indices, function-status bit `FUNCTION_NEEDS_INITIALIZATION`, jack-source enum, and hardware-version enum.
- Dependencies: shared by the RT722 codec and SoundWire bus files.
- Integration role: acts as the register and state contract for all RT722 control, init, and interrupt logic.
- Risks: the constant set is large and version-sensitive; some IDs are subtle, such as `RT722_SDCA_ENT0` being used for function-status controls and `RT722_SDCA_CTL_ACTUAL_POWER_STATE` sharing numeric value `0x10` with function-status/sample-rate control IDs in other contexts.
- Study notes: public prototypes expose index helpers to the bus layer, and the header is where the driver’s version split (`RT722_VA` vs `RT722_VB`) becomes explicit.
