## `sources/bpf-next/sound/soc/codecs/es8375.c`
- I2C ASoC codec driver for Everest ES8375. It wires regmap, clocks, regulators, ALSA mixer controls, DAPM graph, suspend/resume, and codec shutdown sequencing into one mono ADC/DAC component.
- Key state lives in `struct es8375_priv`; `coeff_div[]` is the critical clock-programming table. `es8375_hw_params()` derives `mclk_freq`, reads DMIC enable and regulator voltage, finds a matching coefficient row with `get_coeff()`, then programs `CLK_MGR*`, OSR gain, and serial word length bits.
- Integration points are standard ASoC DAI ops (`.hw_params`, `.mute_stream`, `.set_sysclk`, `.set_fmt`), `snd_soc_component_driver`, and I2C probe with OF/ACPI IDs. The driver depends on `es8375.h` for register/bit definitions and on device properties such as `everest,mclk-src`.
- Risks/study notes: clock setup is exact-table-match only, so unsupported `mclk/rate/vddd/dmic` combinations fail; second chip-ID read ignores `ret`; `S24_3LE` is advertised in `es8375_FORMATS` but not handled explicitly in the format switch; many init/shutdown values are magic register writes with no symbolic sequencing comments.

## `sources/bpf-next/sound/soc/codecs/es8375.h`
- Register map and bitfield header for ES8375. It defines all register addresses, bit shifts, mixer range maxima, supply indices, and a few property constants like `ES8375_MCLK_PIN`/`ES8375_BCLK_PIN`.
- This file is the ABI contract for `es8375.c`: every control, DAPM mute bit, clock write, and chip-ID check uses these macros.
- Risks/study notes: the interface is very low-level and macro-heavy, so correctness depends on datasheet alignment; property encodings like `ES8375_3V3`/`ES8375_1V8` and `ES8375_MCLK_SOURCE` are implicit rather than self-describing.

## `sources/bpf-next/sound/soc/codecs/es8389.c`
- Full stereo ASoC codec driver for ES8389 with larger feature surface than ES8375: ADC/DAC paths, DMIC/AMIC muxing, ALC controls, TDM slot control, DAPM routing, and detailed power-state sequencing.
- `struct es8389_private` tracks regmap, optional `mclk`, supplies, system clock, mode flags, and silicon `version`. `coeff_div[]` is a large lookup table used by `es8389_pcm_hw_params()` to program clock, OSR, DSP, and system registers after selecting by `sysclk`, rate, `vddd`, and DMIC state.
- Integration uses standard ASoC DAI/component registration plus OF matching. `es8389_dmic_set()` is notable because it updates both register state and DAPM power when switching AMIC/DMIC.
- Risks/study notes: `es8389_volatile_register()` marks every register `<= 0xff` volatile, which effectively defeats most regcache value caching; coefficient mismatches only warn and return success, leaving prior clock programming active; `set_tdm_slot()` writes slot count but does not validate masks or widths meaningfully.

## `sources/bpf-next/sound/soc/codecs/es8389.h`
- Register and bitfield definitions for ES8389, including clocking, ADC/DAC formats, TDM control, analog blocks, chip misc/state registers, and mode encodings.
- `es8389.c` relies on this header for all register programming, especially DAI format masks (`ES8389_DAIFMT_*`), data-length masks, and TDM slot packing.
- Risks/study notes: many values are opaque magic encodings from hardware documentation; some macros are masks with embedded shifts (`ES8389_TDM_SLOT`, `ES8389_DATA_LEN_MASK`) and require careful use to avoid double-shifting bugs.

## `sources/bpf-next/sound/soc/codecs/es83xx-dsm-common.c`
- Small ACPI DSM helper module shared by ES83xx-family code. It evaluates a fixed DSM UUID/revision and returns integer-valued platform configuration entries.
- `es83xx_dsm()` wraps `acpi_evaluate_dsm()`, validates handle/object type, and exports a GPL symbol. `es83xx_dsm_dump()` is a diagnostic helper that prints a subset of platform arguments like main mic type, speaker type, and PCM type.
- Integration role is cross-driver support for firmware/platform policy sourced from ACPI rather than DT or codec defaults.
- Risks/study notes: only integer-returning DSM methods are supported; there is no semantic validation of returned values beyond type checking.

## `sources/bpf-next/sound/soc/codecs/es83xx-dsm-common.h`
- Shared constants for ES83xx ACPI DSM arguments and returned values, extracted from an external ASL file. It documents platform mic/speaker topology, GPIO functions, clock hints, gain values, and many Windows-oriented codec tuning fields.
- This header is effectively a firmware/ACPI ABI description that lets Linux drivers ask for board-specific policy using numeric argument IDs.
- Risks/study notes: it contains several duplicated/overloaded numeric slots, notably both `MAIN_CODEC_ADC_GUI_STEP_ARG` and `MAIN_CODEC_ADC_GUI_GAIN_RANGE_ARG` using `0x2c`; comments indicate some fields are not used on Linux, so consumers must be selective.

## `sources/bpf-next/sound/soc/codecs/framer-codec.c`
- Platform ASoC codec wrapper for a generic `struct framer` device. It exposes one DAI and a carrier jack whose state follows framer link status.
- The main logic constrains PCM formats/channels from configured 8-bit TDM slots. `framer_dai_set_tdm_slot()` counts active tx/rx bits, `framer_dai_startup()` installs channel/format/frame-bit rules, and `framer_formats()` derives allowed ALSA formats from total time-slot width.
- Component probe initializes the framer, powers it on, registers an event notifier, and creates a jack named `"carrier"` or `"<prefix> carrier"`. Status changes are handled asynchronously by `carrier_work`.
- Risks/study notes: only slot width 8 is accepted; the DAI advertises only `DSP_B` as auto-selectable; jack status collapses framer link state into simple `LINEIN|LINEOUT` presence with no richer fault signaling.

## `sources/bpf-next/sound/soc/codecs/fs-amp-lib.c`
- Common firmware loader/parser for FourSemi amplifiers. It requests a binary firmware blob, copies it into managed memory, verifies CRC and chip ID, parses table indices, and materializes scene metadata.
- The parser walks `fs_fwm_header -> fs_fwm_table -> fs_fwm_index` structures, stores table pointers by `FS_INDEX_*`, then builds `struct fs_amp_scene` entries with name/register/model/effect pointers. `fs_print_firmware_info()` reports project/device/date strings from the parsed string table.
- Integration role is shared infrastructure for higher-level amp drivers such as `fs210x.c`, which consume parsed scenes and tables instead of embedding tuning in code.
- Risks/study notes: offset validation is local and partial, not a full firmware-size bounds audit; scene parsing assumes required tables exist and are internally consistent; CRC is computed starting at `hdr->crc_size`, so firmware layout must match this exact ABI.

## `sources/bpf-next/sound/soc/codecs/fs-amp-lib.h`
- Packed firmware ABI and shared helper definitions for FourSemi amp firmware. It defines command packages, table/index formats, scene/file/reg tables, firmware header/date layout, and runtime container structs.
- Important symbols are `FS_CMD_DELAY`, `FS_CMD_BURST`, `FS_CMD_UPDATE`, `enum fs_index_type`, `struct fs_amp_scene`, and `struct fs_amp_lib`. `FS_SOC_ENUM_EXT` is a small convenience macro for mixer control declarations.
- Integration role is twofold: on-disk firmware schema for `fs-amp-lib.c`, and in-memory scene model consumed by codec drivers.
- Risks/study notes: `#pragma pack` plus bitfield `struct fs_fwm_date` makes the binary layout compiler/ABI sensitive; `FS_CMD_BURST` is defined here but not implemented by `fs210x.c`.

## `sources/bpf-next/sound/soc/codecs/fs210x.c`
- Full I2C ASoC driver for FourSemi FS2104/FS2105S smart amplifiers. It combines low-level register access, firmware-scene loading, DSP RAM programming, playback sequencing, fault polling, sysfs tuning, and suspend/resume behavior.
- Core state is `struct fs210x_priv`; the most important subsystems are firmware scene handling (`fs210x_set_scene()`, `fs210x_write_dsp_effect()`), hardware clock/rate setup (`fs210x_set_i2s_params()`, `fs210x_get_pll_div()`, `fs210x_set_hw_params()`), and playback lifecycle (`fs210x_dev_play()/stop()`, DAPM event, delayed start/fault work).
- Integration depends on `fs-amp-lib` for external tuning data, `fs210x.h` for register ABI, optional `bclk` clock control, `reset` GPIO, DT `firmware-name`, and bulk regulators. Mixer controls are partly device-specific and partly firmware-scene driven.
- Risks/study notes: command-table execution trusts firmware heavily and does not implement `FS_CMD_BURST`; several write paths accumulate errors with `ret |=`, which can hide the first failing operation; mono playback doubles BCLK by assumption; scene switching while active stops/starts playback and touches DSP RAM, so lock discipline is critical.

## `sources/bpf-next/sound/soc/codecs/fs210x.h`
- Low-level register address and bit-mask header for FS210x/FS2105S. It covers device ID, status/fault bits, I2S sample-rate field, DAC mute bits, DSP access keying, system power states, and burst-write selectors.
- `fs210x.c` uses these macros for all direct hardware programming and status decoding, especially fault reporting from `FS210X_05H_ANASTAT`.
- Risks/study notes: many register names are descriptive but sparsely documented; the header exposes raw control values, so higher-level sequencing correctness lives entirely in the C driver.

## `sources/bpf-next/sound/soc/codecs/gtm601.c`
- Minimal platform codec driver for two voice-modem-style PCM interfaces: `option,gtm601` and `broadmobi,bm818`. It provides static DAI capability descriptors and a tiny DAPM graph.
- The only real logic is `gtm601_platform_probe()`, which picks the matched `snd_soc_dai_driver` via `of_device_get_match_data()` and registers a common component.
- Integration role is a dummy/simple codec endpoint for machine drivers that need fixed-rate/fixed-format PCM links without extra control logic.
- Risks/study notes: capabilities are hard-coded per compatible, there is no runtime negotiation, and there are no mixer controls or power-management hooks.

## `sources/bpf-next/sound/soc/codecs/hda-dai.c`
- Generic ASoC DAI ops for HDA codec streams. It adapts `struct hda_pcm_stream` open/close/prepare/cleanup callbacks into the ASoC DAI lifecycle.
- `hda_codec_dai_startup()` and `hda_codec_dai_shutdown()` manage `snd_hda_codec_pcm_get/put()` around legacy stream ops. `hda_codec_dai_prepare()` computes HDA stream format words from ALSA runtime parameters and calls `snd_hda_codec_prepare()`.
- Integration role is shared glue exported as `snd_soc_hda_codec_dai_ops`, used by the dynamic HDA bridge in `hda.c`.
- Risks/study notes: this layer assumes DMA data has already been initialized with valid `hda_pcm_stream` pointers; failures are logged but not deeply contextualized beyond stream info.

## `sources/bpf-next/sound/soc/codecs/hda.c`
- Dynamic HDA-to-ASoC bridge for modern HD-audio codecs. It creates one ASoC DAI per parsed HDA PCM, registers DAPM widgets/routes for non-display codecs, and manages the HDA codec lifecycle on attach/detach.
- `hda_codec_create_dais()` derives ASoC stream caps from each `struct hda_pcm`; `hda_codec_probe()` powers the link, creates the HDA codec device, initializes regmap, runs the legacy codec probe, parses PCMs, registers DAIs, and completes control registration for non-display codecs.
- Integration exports `soc_hda_ext_bus_ops` so an HD-audio extended bus can hand codec devices to ASoC. Display codecs are special-cased because they depend on i915/display power integration.
- Risks/study notes: probe/remove error handling is intricate because PM, link refs, display power, codec registration, and DAI registration must unwind in order; DAPM widgets are fixed to three AIF/pin pairs and are not topology-derived.

## `sources/bpf-next/sound/soc/codecs/hda.h`
- Small shared header for the dynamic HDA bridge. It provides `hda_codec_is_display(codec)` and declares exported DAI ops, bus ops, and `hda_codec_probe_complete()`.
- Integration role is purely glue between `hda.c` and `hda-dai.c`.
- Risks/study notes: display detection is vendor-ID based and assumes Intel display codecs use `0x8086` in the upper 16 bits.

## `sources/bpf-next/sound/soc/codecs/hdac_hda.c`
- Older ASoC extension layer for reusing legacy HDA codec drivers with fixed DAIs. It registers generic analog/digital/alt-analog DAIs, plus fixed HDMI DAIs when `need_display_power` is set.
- `hdac_hda_priv` caches per-DAI `stream_tag` and prepared HDA format values. DAI ops map ASoC DAIs to legacy `hda_pcm` entries, call stream open/close/prepare/cleanup, and use `snd_hdac_stream_format()` to build HDA stream words from ALSA params.
- Component probe creates the HDA codec device, optionally loads a patch firmware via module parameter `patch[]`, initializes regmap, runs the legacy codec probe, parses PCMs, and builds controls for non-HDMI codecs. Device probe registers either the generic or HDMI-specific component/DAI set.
- Risks/study notes: DAI-to-PCM matching is name-based (`"Analog"`, `"Digital"`, `"HDMI N"`) and therefore heuristic; advertised stub caps are broad and only later constrained by the codec; PM/link handling differs from `hda.c`, so the two bridges are similar in purpose but not interchangeable internally.

## `sources/bpf-next/sound/soc/codecs/hdac_hda.h`
- Shared definitions for `hdac_hda.c`: DAI ID enum, per-DAI cached stream info, and the private container holding codec pointer, display-power flag, and device index.
- Integration role is internal state plumbing for the legacy-HDA ASoC bridge and its callers.
- Risks/study notes: the fixed DAI ID layout is part of the bridge’s internal mapping contract, so any new DAI class requires coordinated updates to multiple tables/switches.

## `sources/bpf-next/sound/soc/codecs/hdac_hdmi.c`
- Large Intel HDA-HDMI ASoC codec driver. It discovers HDMI converters and pins from HDA widgets, models MST-capable pins as multiple ports, parses ELD data from the DRM audio component, builds dynamic DAPM widgets/routes, exposes HDMI DAIs, and manages channel mapping, infoframes, and jack reporting.
- Important structures are `hdac_hdmi_cvt`, `hdac_hdmi_pin`, `hdac_hdmi_port`, `hdac_hdmi_pcm`, and `hdac_hdmi_priv`. Key flows include NID discovery (`hdac_hdmi_parse_and_map_nid()`), ELD/presence handling (`hdac_hdmi_present_sense*()`, notifier callback), dynamic DAPM construction (`create_fill_widget_route_map()`), and playback programming in DAPM events (`hdac_hdmi_setup_audio_infoframe()`, converter/pin power-up).
- Integration is deep: it uses HDA verbs and runtime PM, DRM ELD/audio-component hooks, ALSA HDMI channel-map helpers, device links to the card device, and extended HD-audio bus probing. Runtime PM explicitly toggles display power and codec link state.
- Risks/study notes: several mappings are hard-coded or platform-assumptive, such as vendor NIDs, `pin_nid = port + 0x04`, and `HDA_MAX_PORTS = 3`; state is split across DAPM, notifier work, and jack/ELD tracking, so race analysis matters; user mux selection can conflict with runtime connection-list changes managed by display firmware/driver.
