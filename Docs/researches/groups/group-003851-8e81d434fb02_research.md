## `sources/bpf-next/include/sound/hda_codec.h`
- Primary legacy HD-audio codec API: defines `hda_bus`, `hda_codec`, PCM-facing `hda_pcm` / `hda_pcm_stream`, driver wrapper `hda_codec_driver`, and callback tables `hda_codec_ops` / `hda_pcm_ops`.
- Important symbols: codec-id helper macros (`HDA_CODEC_ID_*`), bus/codec list helpers, read/write wrappers over `snd_hdac_*`, pin/SPDIF/PCM helpers, power-management helpers, and optional DSP/patch-loader entry points gated by `CONFIG_SND_HDA_*`.
- Dependencies: ALSA core types (`snd_card`, `snd_pcm`, `snd_hwdep`, `snd_array`), generic HD-audio core from `hdaudio.h`, verb constants from `hda_verbs.h`, and regmap helpers from `hda_regmap.h`.
- Integration role: this is the bridge between generic HD-audio transport and vendor codec drivers; drivers fill `spec`, declare PCMs/controls, manage unsolicited events, and participate in bus reset/runtime PM flows.
- Risks/study notes: many state bits are concurrency-sensitive (`shutdown`, `cached_write`, PM flags, jack polling); feature availability changes materially with config options; `snd_hda_codec_write_sync()` intentionally uses read semantics, which is easy to misunderstand when auditing side effects.

## `sources/bpf-next/include/sound/hda_component.h`
- Small compatibility layer between HD-audio and DRM audio-component infrastructure.
- Important symbols: `snd_hdac_set_codec_wakeup`, `snd_hdac_display_power`, `snd_hdac_sync_audio_rate`, `snd_hdac_acomp_get_eld`, init/exit/notifier helpers, plus `HDA_CODEC_IDX_CONTROLLER`.
- Dependencies: `drm/drm_audio_component.h` and core `hdac_bus` / `hdac_device`.
- Integration role: lets HDA codecs coordinate ELD, display power, and rate sync with display/GPU drivers.
- Risks/study notes: under `!CONFIG_SND_HDA_COMPONENT` most APIs degrade to no-op or `-ENODEV`; callers must tolerate absent display-side coordination.

## `sources/bpf-next/include/sound/hda_hwdep.h`
- Defines the HD-audio hwdep userspace ABI for raw verb access.
- Important symbols: verb packing via `HDA_VERB()`, `struct hda_verb_ioctl`, and ioctls `HDA_IOCTL_PVERSION`, `HDA_IOCTL_VERB_WRITE`, `HDA_IOCTL_GET_WCAP`.
- Dependencies: kernel ioctl encoding and UAPI-sized integer types.
- Integration role: used by hwdep implementations to expose low-level codec debugging/programming hooks.
- Risks/study notes: this is effectively privileged hardware poking; ABI is compact and stable-looking, so field layout and ioctl numbers are compatibility-sensitive.

## `sources/bpf-next/include/sound/hda_i915.h`
- Thin specialization for Intel i915/display-audio integration on top of `hda_component.h`.
- Important symbols: `snd_hdac_i915_set_bclk`, `snd_hdac_i915_init`, and always-available `snd_hdac_i915_exit()` delegating to `snd_hdac_acomp_exit`.
- Dependencies: `CONFIG_SND_HDA_I915`, HDA component layer.
- Integration role: optional hookup for display clock and audio-component registration on Intel graphics systems.
- Risks/study notes: stubbed `-ENODEV` behavior when disabled means callers must branch on return values rather than assuming i915 support.

## `sources/bpf-next/include/sound/hda_register.h`
- Register map and bit definitions for Azalia/HD-audio controllers and their extended capabilities.
- Important symbols: `AZX_REG_*` controller/stream offsets, CORB/RIRB bits, capability IDs, multi-link/SPB/GTS/PP/DRSM constants, buffer limits (`AZX_MAX_BDL_ENTRIES`, `AZX_MAX_BUF_SIZE`), and stream-position helpers.
- Dependencies: generic HD-audio stream helpers from `hdaudio.h`, low-level MMIO access, endian helpers.
- Integration role: foundational hardware contract for controller drivers and stream engines.
- Risks/study notes: many registers are generation-specific; comments note historical quirks and spec limits; wrong use of ALT-specific multi-link fields or capability offsets would cause subtle platform-only bugs.

## `sources/bpf-next/include/sound/hda_regmap.h`
- Regmap-based caching/encoding helpers for HD-audio codec verbs and amp controls.
- Important symbols: `snd_hdac_regmap_encode_verb`, `snd_hdac_regmap_encode_amp*`, raw read/write/update entry points, AMP helpers, sync helpers, and `AC_AMP_FAKE_MUTE`.
- Dependencies: Linux regmap, `hdac_device`, verb constants from `hda_verbs.h`.
- Integration role: abstracts verbs as pseudo-registers so codec drivers can cache and sync state instead of issuing every verb directly.
- Risks/study notes: pseudo-register encoding packs NID/verb/control bits into synthetic addresses, so audits must distinguish “real MMIO register” from “cached verb”; lazy caching and uncached reads matter for wakeup/runtime PM correctness.

## `sources/bpf-next/include/sound/hda_verbs.h`
- Canonical constant set for HD-audio verbs, parameters, widget capabilities, pin config fields, unsolicited response bits, and jack/device enums.
- Important symbols: `AC_VERB_*`, `AC_PAR_*`, `AC_WCAP_*`, `AC_PINCAP_*`, `AC_PWRST_*`, amplifier field macros, HDMI/ELD/DIP definitions, and default configuration bitfields.
- Dependencies: mostly standalone constant header consumed by all HDA layers.
- Integration role: shared ABI/spec vocabulary for controller code, codec parsers, mixers, HDMI paths, and debugging tools.
- Risks/study notes: many values reuse bits in context-specific ways (`AC_PINCAP_LR_SWAP` vs `AC_PINCAP_HDMI`); parsing code must apply the right semantic domain.

## `sources/bpf-next/include/sound/hdaudio.h`
- Core generic HD-audio framework: device, driver, bus, ring buffer, and stream abstractions beneath legacy and ASoC HDA stacks.
- Important symbols: `hdac_device`, `hdac_driver`, `hdac_bus`, `hdac_stream`, `snd_hdac_*` bus/codec/stream APIs, power-management helpers, aligned MMIO helpers, generic `snd_array`, and controller matching macros.
- Dependencies: Linux device/PCI/PM/timecounter APIs, ALSA PCM/memalloc, `hda_verbs.h`, Intel i915 component header.
- Integration role: transport/control-plane center of HDA; higher-level codec headers mostly wrap these types and APIs.
- Risks/study notes: broad state surface area (CORB/RIRB, unsolicited queues, runtime PM, stream timestamps, link power); config-dependent no-op PM helpers can hide missing power sequencing in test builds.

## `sources/bpf-next/include/sound/hdaudio_ext.h`
- Extension layer for HD-audio enhanced capabilities used by ASoC-style HDA controllers/codecs.
- Important symbols: extended bus init/exit, `hdac_ext_stream`, `hdac_ext_link`, PP/multi-link helpers, decouple/coupled stream management, and `HDA_CODEC_REV_EXT_ENTRY`.
- Dependencies: core `hdaudio.h` and controller capability definitions from `hda_register.h`.
- Integration role: adds processing-pipe, link-vs-host stream separation, and extended-link power/refcount APIs needed on newer Intel-style DSP/HDA platforms.
- Risks/study notes: decoupled host/link state introduces another axis of lifetime/locking complexity; callers must keep `type` ownership straight when assigning/releasing streams.

## `sources/bpf-next/include/sound/hdmi-codec.h`
- Public ASoC-facing API for generic HDMI codec/encoder drivers.
- Important symbols: `hdmi_codec_daifmt`, `hdmi_codec_params`, callback table `hdmi_codec_ops`, platform data `hdmi_codec_pdata`, and `HDMI_CODEC_DRV_NAME`.
- Dependencies: OF graph, Linux HDMI infoframes, ASoC core, IEC958 definitions.
- Integration role: standard contract between CPU DAI side and HDMI encoder components for startup, parameter programming, mute, ELD, DAI discovery, and plug callbacks.
- Risks/study notes: either `prepare` or `hw_params` is mandatory by comment, but not enforced in type system; board data flags (`i2s`, `spdif`, no-capture/playback variants) materially shape exposed capabilities.

## `sources/bpf-next/include/sound/hwdep.h`
- Generic ALSA “hardware dependent” device abstraction.
- Important symbols: `snd_hwdep_ops`, `snd_hwdep`, and allocator `snd_hwdep_new`.
- Dependencies: ALSA card core, file operations concepts, OSS emulation option.
- Integration role: common container for low-level device-specific interfaces such as HDA verbs, DSP loaders, FM synth control, or CSP firmware tools.
- Risks/study notes: file-op surface is broad and mostly optional; drivers must manage exclusivity, `used` refcounting, and private cleanup carefully.

## `sources/bpf-next/include/sound/i2c.h`
- ALSA-local I2C bus/device abstraction, including bit-banged buses.
- Important symbols: `snd_i2c_bus`, `snd_i2c_device`, `snd_i2c_bit_ops`, `snd_i2c_ops`, create/free helpers, and bus-level lock helpers.
- Dependencies: ALSA card core, linked lists, mutexes.
- Integration role: legacy sound drivers can host auxiliary chips (mixers, volume controllers, tuners) without directly depending on Linux I2C core.
- Risks/study notes: this is parallel infrastructure, not the modern kernel I2C subsystem; shared-master locking and custom midlevel ops deserve scrutiny in mixed-driver environments.

## `sources/bpf-next/include/sound/info.h`
- ALSA proc/info infrastructure for card/module diagnostic nodes.
- Important symbols: `snd_info_buffer`, `snd_info_entry`, text/op callback structures, creation/register/free helpers, `snd_iprintf`, and convenience helpers like `snd_card_ro_proc_new`.
- Dependencies: procfs/seq_file when enabled, ALSA card core.
- Integration role: exposes runtime diagnostics, codec proc dumps, OSS info, and driver-specific debug/control text files.
- Risks/study notes: almost everything becomes stubbed when `CONFIG_SND_PROC_FS` is off; code using proc callbacks must not assume the underlying node exists.

## `sources/bpf-next/include/sound/initval.h`
- Default module-parameter values and optional legacy resource probing helpers.
- Important symbols: `SNDRV_DEFAULT_*` macros and conditional helpers to find free I/O ports, IRQs, and DMA channels.
- Dependencies: legacy ISA-style resource APIs and `SNDRV_CARDS`.
- Integration role: used by older card drivers to define consistent default arrays and optional auto-probing behavior.
- Risks/study notes: legacy probing helpers actually request/release global resources as a test; this is inherently racy/dated and only compiled under explicit legacy feature macros.

## `sources/bpf-next/include/sound/intel-dsp-config.h`
- Selector API for Intel audio stack choice on PCI/ACPI platforms.
- Important symbols: `SND_INTEL_DSP_DRIVER_*` enum and probe helpers `snd_intel_dsp_driver_probe` / `snd_intel_acpi_dsp_driver_probe`.
- Dependencies: PCI, ACPI ID sizing, Kconfig gating.
- Integration role: lets platform code choose legacy HDA vs SST/SOF/AVS paths.
- Risks/study notes: stub fallback returns `SND_INTEL_DSP_DRIVER_ANY`, so real policy only exists when `CONFIG_SND_INTEL_DSP_CONFIG` is enabled.

## `sources/bpf-next/include/sound/intel-nhlt.h`
- Data structures and helper prototypes for Intel NHLT ACPI table parsing.
- Important symbols: packed `wav_fmt*`, `nhlt_*` endpoint/table/config structs, device/link enums, DMIC geometry constants, and helpers like `intel_nhlt_get_endpoint_blob`.
- Dependencies: ACPI headers and `CONFIG_SND_INTEL_NHLT`.
- Integration role: supplies topology/config blobs for DMIC/SSP/HDA audio devices on Intel platforms.
- Risks/study notes: all table structs are `__packed`, so any code walking them must be strict about byte layout; disabled-config stubs return innocuous defaults or `NULL`.

## `sources/bpf-next/include/sound/jack.h`
- Generic ALSA jack abstraction for reporting insert/remove/button events.
- Important symbols: `enum snd_jack_types`, `snd_jack`, `snd_jack_new`, `snd_jack_add_new_kctl`, `snd_jack_set_key`, `snd_jack_report`.
- Dependencies: ALSA card core, optional input-device integration.
- Integration role: normalizes mechanical and logical jack state across codec drivers and user-visible controls/input events.
- Risks/study notes: enum values are bitmasks and explicitly must stay in sync with a lookup table in implementation; config stubs can hide missing runtime behavior.

## `sources/bpf-next/include/sound/madera-pdata.h`
- Platform data schema for Cirrus Madera codec configuration.
- Important symbols: array-size constants and `struct madera_codec_pdata` fields for channel clocks, DMIC refs, input modes, mono outputs, and PDM speaker formats.
- Dependencies: only basic types.
- Integration role: board/platform code can preconfigure analog/digital routing constraints for Madera-family codecs.
- Risks/study notes: array dimensions encode hardware limits; callers must map indexes to datasheet semantics correctly.

## `sources/bpf-next/include/sound/max9768.h`
- Minimal platform data for MAX9768 amplifier.
- Important symbols: `struct max9768_pdata` and `MAX9768_FLAG_CLASSIC_PWM`.
- Dependencies: none beyond standard types.
- Integration role: board-level knob for modulation mode selection.
- Risks/study notes: intentionally tiny; behavior likely entirely driven by one flag and datasheet interpretation.

## `sources/bpf-next/include/sound/max98088.h`
- Platform data for MAX98088 codec, including EQ tables and mic/receiver mode selection.
- Important symbols: `max98088_eq_cfg`, `max98088_pdata`, `receiver_mode`, and digital mic mode bits.
- Dependencies: integer types only.
- Integration role: lets board files attach firmware-like tuning blobs and fixed wiring choices to the codec driver.
- Risks/study notes: EQ arrays are raw register-sized coefficient sets; lifetime/ownership of `eq_cfg` storage is external to the driver contract.

## `sources/bpf-next/include/sound/max98090.h`
- Small platform-data contract for MAX98090 microphone wiring.
- Important symbols: `struct max98090_pdata` with four digital-mic mode bits.
- Dependencies: none beyond integer types.
- Integration role: conveys analog vs digital microphone selection per input pin group.
- Risks/study notes: pure board description; no validation visible here.

## `sources/bpf-next/include/sound/max98095.h`
- Platform data for MAX98095 with EQ/biquad tuning and jack-detect setup.
- Important symbols: `max98095_eq_cfg`, `max98095_biquad_cfg`, `max98095_pdata`, `jack_detect_pin5en`, and `jack_detect_delay`.
- Dependencies: integer types only.
- Integration role: board-provided DSP tuning plus hardware wiring/jack-detect characteristics.
- Risks/study notes: delay comment encodes a formula (`4 * (delay + 1)`), so wrong units in board data would silently change detection timing.

## `sources/bpf-next/include/sound/memalloc.h`
- ALSA DMA/memory allocation API for PCM and related buffers.
- Important symbols: `snd_dma_device`, `snd_dma_buffer`, `SNDRV_DMA_TYPE_*`, allocation/free/mmap/sync helpers, SG-buffer accessors, and device-managed allocation wrappers.
- Dependencies: DMA direction APIs, page helpers, optional DMA support.
- Integration role: common allocator used by PCM, HD-audio ring buffers, and other DMA-capable audio engines.
- Risks/study notes: buffer semantics vary strongly by type (contiguous, vmalloc, SG, noncoherent); callers must honor `need_sync` and use the right address/page accessor for noncontig buffers.

## `sources/bpf-next/include/sound/minors.h`
- Defines ALSA device minor-number layout for native and OSS compatibility devices.
- Important symbols: `SNDRV_MINOR_*`, device-type enums/macros, per-card/device extraction helpers, and OSS aliases/types.
- Dependencies: Kconfig choice of dynamic vs fixed minors.
- Integration role: stable numbering contract for char-device registration and autoload aliases.
- Risks/study notes: meaning of type constants changes under `CONFIG_SND_DYNAMIC_MINORS`; code must use symbolic helpers instead of hardcoded numbers.

## `sources/bpf-next/include/sound/mixer_oss.h`
- OSS mixer compatibility structures, compiled only when mixer-OSS support is enabled.
- Important symbols: `snd_mixer_oss_slot`, `snd_mixer_oss`, `snd_mixer_oss_file`, and `snd_mixer_oss_ioctl_card`.
- Dependencies: ALSA card core and proc entry types.
- Integration role: maps ALSA mixer/control state into OSS mixer slots and recsrc semantics.
- Risks/study notes: this is compatibility infrastructure with driver-provided callbacks; masking and exclusive recsrc behavior are easy places for semantic drift.

## `sources/bpf-next/include/sound/mpu401.h`
- Core declarations for MPU-401 UART MIDI devices and compatibles.
- Important symbols: hardware IDs `MPU401_HW_*`, mode/info flags, `snd_mpu401` state, interrupt helpers, and `snd_mpu401_uart_new`.
- Dependencies: raw MIDI core and IRQ APIs.
- Integration role: reusable MIDI UART backend shared by many ISA/PCI sound drivers.
- Risks/study notes: driver behavior depends heavily on flags like `MMIO`, `IRQ_HOOK`, `NO_ACK`, and timer use; open/trigger state is bitfield-driven and concurrency-sensitive.

## `sources/bpf-next/include/sound/omap-hdmi-audio.h`
- OMAP-specific HDMI audio support interface.
- Important symbols: `omap_dss_audio`, `omap_hdmi_audio_ops`, and `omap_hdmi_audio_pdata`.
- Dependencies: OMAP DSS platform data, IEC958/CEA audio structures.
- Integration role: ties ALSA/ASoC HDMI audio logic to OMAP display subsystem callbacks and DMA address exposure.
- Risks/study notes: callback contract includes abort/start/stop/config paths; platform data must remain synchronized with display driver versioning.

## `sources/bpf-next/include/sound/opl3.h`
- Full register/spec and software state header for Yamaha OPL2/OPL3/OPL4 FM synthesis support.
- Important symbols: large register/bit macro set, FM patch/instrument structs, `snd_opl3_voice`, `snd_opl3`, and creation/hwdep/sequencer entry points.
- Dependencies: hwdep, timer, sequencer, OSS sequencer, FM UAPI.
- Integration role: central FM synth backend for legacy cards, exposing both direct hwdep control and sequencer-driven voice allocation.
- Risks/study notes: many code paths are behind sequencer configs; voice allocation, note-off timing, and 2-op vs 4-op connection rules are complex and worth tracing in implementation.

## `sources/bpf-next/include/sound/opl4.h`
- Very small extension API for OPL4 devices.
- Important symbols: forward declaration of `snd_opl4` and `snd_opl4_create`.
- Dependencies: reuses `opl3.h`.
- Integration role: OPL4 creation returns both OPL3 FM and OPL4 PCM-ish objects for combined devices.
- Risks/study notes: all substantive behavior lives elsewhere; this header mostly signals layering.

## `sources/bpf-next/include/sound/pcm-indirect.h`
- Inline helper algorithms for indirect PCM transfer between software and hardware ring buffers.
- Important symbols: `snd_pcm_indirect`, copy callback type, and playback/capture transfer/pointer helpers.
- Dependencies: ALSA PCM runtime semantics (`appl_ptr`, `boundary`, byte/frame helpers).
- Integration role: useful for simple drivers where hardware and ALSA ring buffers differ and data must be copied/queued manually.
- Risks/study notes: xrun detection is pointer math heavy; `hw_queue_size == 0` special-cases to full buffer size; callers must keep byte counts and wrap logic consistent.

## `sources/bpf-next/include/sound/pcm.h`
- Core ALSA PCM API and data model.
- Important symbols: `snd_pcm_hardware`, `snd_pcm_ops`, `snd_pcm_runtime`, `snd_pcm_substream`, `snd_pcm`, huge sets of format/rate constants, constraints APIs, locking helpers, transfer helpers, chmap API, and status ioctls.
- Dependencies: nearly all ALSA core infrastructure plus DMA/mmap/poll/PM/QoS.
- Integration role: foundational contract for every PCM driver and much user-visible ABI.
- Risks/study notes: this header mixes ABI, driver API, inline math, and config-dependent compatibility layers; stream locking, runtime state transitions, and managed-buffer semantics are central study areas.

## `sources/bpf-next/include/sound/pcm_drm_eld.h`
- Helpers and data model for parsed HDMI ELD/CEA audio capability handling.
- Important symbols: ELD and audio coding enums, `snd_cea_sad`, `snd_parsed_hdmi_eld`, `snd_parse_eld`, `snd_pcm_hw_constraint_eld`, and proc-print helper.
- Dependencies: device core, PCM runtime, optional procfs.
- Integration role: constrains PCM capabilities to sink-advertised HDMI/DP audio support and exposes parsed diagnostics.
- Risks/study notes: ELD parsing is format-sensitive and bounded by small fixed maxima (`ELD_MAX_SAD`, `ELD_MAX_MNL`); sink misreports are likely an implementation concern.

## `sources/bpf-next/include/sound/pcm_iec958.h`
- Small helper API for building IEC958 consumer channel-status bytes.
- Important symbols: `snd_pcm_create_iec958_consumer_default`, runtime and hw_params-based fill/create helpers.
- Dependencies: PCM runtime/hw_params and basic integer types.
- Integration role: shared utility for S/PDIF and HDMI-like digital audio paths needing correct channel-status programming.
- Risks/study notes: this is helper-only; semantic correctness depends on caller passing buffer lengths and runtime/params matching the actual stream.

## `sources/bpf-next/include/sound/pcm_oss.h`
- Internal data structures for PCM OSS emulation.
- Important symbols: `snd_pcm_oss_setup`, `snd_pcm_oss_runtime`, `snd_pcm_oss_file`, per-substream/stream/pcm wrappers.
- Dependencies: compiled into PCM core when OSS emulation is enabled.
- Integration role: stores translation state between OSS fragment/buffer semantics and native ALSA PCM runtime.
- Risks/study notes: many flags encode historical quirks (`buggyptr`, `partialfrag`, `nosilence`); this is mostly compatibility baggage but can still affect runtime behavior.

## `sources/bpf-next/include/sound/pcm_params.h`
- Inline helper layer for manipulating `snd_mask`, `snd_interval`, and selecting PCM hw_params values.
- Important symbols: first/last/value helpers, mask operations, interval operations, and parameter extractors like `params_format`, `params_period_bytes`, `params_width`.
- Dependencies: `pcm.h` and bit primitives.
- Integration role: utility toolkit used by PCM drivers and core constraint code to refine capability spaces.
- Risks/study notes: the APIs are simple but central; empty/single/open interval semantics are easy to misuse when debugging constraint failures.

## `sources/bpf-next/include/sound/pt2258.h`
- Interface for PT2258 I2C volume controller integration.
- Important symbols: `snd_pt2258` state, `snd_pt2258_reset`, and `snd_pt2258_build_controls`.
- Dependencies: ALSA card + local ALSA I2C abstractions.
- Integration role: helper backend for sound drivers embedding this external volume chip.
- Risks/study notes: volume is modeled as six raw channel bytes plus mute state; actual register mapping lives in implementation.

## `sources/bpf-next/include/sound/pxa2xx-lib.h`
- Exported helper prototypes for PXA2xx PCM and AC97 implementations.
- Important symbols: PCM ops (`pxa2xx_pcm_*`, `pxa2xx_soc_pcm_*`) and AC97 reset/read/write/hw probe helpers.
- Dependencies: platform device, PCM, ASoC component/runtime types.
- Integration role: shared library surface for PXA machine drivers/components.
- Risks/study notes: header is prototype-only; important split is legacy PCM API vs newer ASoC component-oriented wrappers.

## `sources/bpf-next/include/sound/q6usboffload.h`
- Minimal struct describing Qualcomm DSP USB backend offload parameters.
- Important symbols: `struct q6usb_offload` with `dev`, `iommu_domain`, interrupter number, and stream ID.
- Dependencies: device and IOMMU types.
- Integration role: board/runtime glue object for USB audio offload paths into QDSP6.
- Risks/study notes: no helper APIs here; lifetime/ownership of IOMMU domain and device are external.

## `sources/bpf-next/include/sound/rawmidi.h`
- Core ALSA raw MIDI API and data model.
- Important symbols: `snd_rawmidi`, `snd_rawmidi_substream`, runtime and ops structs, kernel read/write/open helpers, receive/transmit helpers, and device-tie helper.
- Dependencies: ALSA info/proc infrastructure, IRQ/waitqueue/workqueue/device core, optional sequencer.
- Integration role: generic MIDI byte-stream layer used by UART devices, synth frontends, and sequencer bridging.
- Risks/study notes: input/output buffering, event deferral work, and append/open/use counts are concurrency-sensitive; UMP-related fields (`align`, `inactive`) hint at mixed legacy/new framing modes.

## `sources/bpf-next/include/sound/rt1015.h`
- Platform data for RT1015 amplifier/codec.
- Important symbols: `rt1015_platform_data.power_up_delay_ms`.
- Dependencies: none.
- Integration role: board-provided power sequencing delay.
- Risks/study notes: single-field contract; timing correctness depends entirely on platform values.

## `sources/bpf-next/include/sound/rt1318.h`
- Platform data for RT1318.
- Important symbols: `rt1318_platform_data.init_r0_l` and `init_r0_r`.
- Dependencies: none.
- Integration role: exposes initial left/right calibration or impedance values to the driver.
- Risks/study notes: semantics are opaque from header alone; values look hardware-tuning specific.

## `sources/bpf-next/include/sound/rt286.h`
- Platform data for RT286 codec.
- Important symbols: `rt286_platform_data` with `cbj_en` and `gpio2_en`.
- Dependencies: none.
- Integration role: board wiring flags for combo jack and GPIO2 usage.
- Risks/study notes: simple boolean contract, but these flags likely gate jack-detect behavior and GPIO muxing.

## `sources/bpf-next/include/sound/rt298.h`
- Platform data for RT298, extending RT286-style options.
- Important symbols: `cbj_en`, `gpio2_en`, `suspend_power_off`.
- Dependencies: none.
- Integration role: board-level control over combo jack/GPIO routing and suspend power policy.
- Risks/study notes: `suspend_power_off` changes PM behavior materially and can interact with resume/pop/jack detection issues.

## `sources/bpf-next/include/sound/rt5514.h`
- Platform data for RT5514.
- Important symbols: `dmic_init_delay`, `dsp_calib_clk_name`, `dsp_calib_clk_rate`.
- Dependencies: none.
- Integration role: delays digital-mic bring-up and identifies a calibration clock for DSP workflows.
- Risks/study notes: external clock naming/rate must match platform clock tree.

## `sources/bpf-next/include/sound/rt5659.h`
- Platform data and enums for RT5659 pin muxing and jack-detect source.
- Important symbols: DMIC1/DMIC2 data-pin enums, `rt5659_jd_src`, and `rt5659_platform_data` fields for differential inputs, GPIOs, and jack source.
- Dependencies: none.
- Integration role: maps board wiring to codec pin-selection logic.
- Risks/study notes: GPIO numbers and enum choices are mutually constraining; wrong DMIC/jack source selection will silently misroute signals.

## `sources/bpf-next/include/sound/rt5660.h`
- Platform data for RT5660.
- Important symbols: `rt5660_dmic1_data_pin` enum and fields `in1_diff`, `in3_diff`, `use_ldo2`, `poweroff_codec_in_suspend`.
- Dependencies: none.
- Integration role: board-specific analog topology and PM policy description.
- Risks/study notes: suspend power-off choice is operationally significant for resume latency and state retention.

## `sources/bpf-next/include/sound/rt5663.h`
- Platform data for RT5663 calibration/tuning.
- Important symbols: manual DC offset fields and impedance sensing table/count.
- Dependencies: none.
- Integration role: supplies factory/board tuning values and optional impedance-sensing lookup data.
- Risks/study notes: pointer `impedance_sensing_table` implies externally managed storage and count consistency requirements.

## `sources/bpf-next/include/sound/rt5665.h`
- Platform data for RT5665 input modes, DMIC pins, jack detect, and SAR headset type.
- Important symbols: DMIC pin enums, `rt5665_jd_src`, booleans for differential inputs, and `sar_hs_type`.
- Dependencies: none.
- Integration role: board wiring/schema for Realtek codec bring-up.
- Risks/study notes: many boolean+enum combinations; validation likely lives in driver and may be incomplete.

## `sources/bpf-next/include/sound/rt5668.h`
- Platform data for RT5668 DMIC routing and jack detect.
- Important symbols: DMIC data/clock enums, `rt5668_jd_src`, and `rt5668_platform_data`.
- Dependencies: none.
- Integration role: pinmux description for a smaller Realtek codec family member.
- Risks/study notes: concise but hardware-specific; clock/data pin mismatch would break DMIC capture.

## `sources/bpf-next/include/sound/rt5682.h`
- Platform data for RT5682 with DMIC routing, jack-detect timing, and DAI clock names.
- Important symbols: DMIC and JD enums, `rt5682_dai_clks`, delay/rate fields, `dmic_clk_driving_high`, and `dai_clk_names`.
- Dependencies: none.
- Integration role: richer board configuration for pin routing, debounce/delay tuning, DMIC clocking, and named DAI clocks.
- Risks/study notes: string clock-name array couples board data to clock-provider naming; timing fields likely interact with button/jack detection robustness.

## `sources/bpf-next/include/sound/rt5682s.h`
- Platform data for RT5682S/RT5682I-VS variant.
- Important symbols: DMIC/JD/DAI-clock enums, LDO DAC reference enum values, delays, and `dai_clk_names`.
- Dependencies: none.
- Integration role: variant-specific board config with extra analog-mic delay and LDO/DAC reference selection.
- Risks/study notes: anonymous enum for `ldo_dacref` is part of the contract; numeric stability matters if used in firmware/board code.

## `sources/bpf-next/include/sound/sb.h`
- Shared core header for Sound Blaster family drivers.
- Important symbols: hardware enum `sb_hw_type`, open/mode/rate flags, giant DSP/mixer register macro set, main `snd_sb` struct, and exported DSP/mixer/PCM/MIDI helpers.
- Dependencies: PCM, rawmidi, IRQ, IO/MMIO.
- Integration role: central state and register vocabulary for SB8/SB16/ALS variants, mixer handling, PCM engine, and MIDI UART.
- Risks/study notes: heavy hardware-version branching; many magic register values and inline ACK helpers mean implementation bugs are likely hardware-specific and timing-sensitive.

## `sources/bpf-next/include/sound/sb16_csp.h`
- Control surface for the SB16/AWE32 CSP auxiliary processor.
- Important symbols: known program indices, `snd_sb_csp_ops`, `snd_sb_csp` runtime state, and constructor `snd_sb_csp_new`.
- Dependencies: `sb.h`, hwdep, firmware loading, UAPI `sb16_csp.h`.
- Integration role: firmware-backed processing unit layered on top of SB DSP for codec/QSound-style features.
- Risks/study notes: exclusive-use and firmware program state are explicit; accepted format/channel/rate fields suggest runtime matching logic that can fail in subtle ways.

## `sources/bpf-next/include/sound/sdca.h`
- Core SoundWire Device Class Audio discovery/registration helpers and metadata.
- Important symbols: `sdca_function_desc`, `sdca_device_data`, `sdca_quirk` enum, and ACPI/SDW lookup/register helpers.
- Dependencies: ACPI, firmware nodes, SoundWire slave types, Kconfig.
- Integration role: discovers SDCA functions from firmware and registers per-function devices on SDW slaves.
- Risks/study notes: function count is capped at `SDCA_MAX_FUNCTION_COUNT`; quirk handling is explicit and likely essential for real hardware variation.

## `sources/bpf-next/include/sound/sdca_asoc.h`
- ASoC helper layer for projecting SDCA function metadata into widgets, controls, DAIs, and stream constraints.
- Important symbols: convenience macros `SDCA_SINGLE_Q78_TLV` / `SDCA_DOUBLE_Q78_TLV`, population helpers, constraint/port/hw_params helpers, and custom Q7.8 volume getters/setters.
- Dependencies: ASoC control/component/DAI types, regmap, SDCA function descriptors.
- Integration role: converts generic SDCA function descriptions into concrete ASoC component wiring.
- Risks/study notes: macros build `soc_mixer_control` objects inline via compound literals; callers must ensure lifetime/context is compatible with usage patterns.

## `sources/bpf-next/include/sound/sdca_fdl.h`
- Firmware Download Logic support for SDCA functions, including interrupt-driven transfer state.
- Important symbols: `fdl_state`, `SDCA_CTL_XU_FDL*` handshake masks/states, and helpers `sdca_fdl_alloc_state`, `sdca_fdl_process`, `sdca_fdl_sync`, `sdca_reset_function`.
- Dependencies: completions, delayed work, mutexes, regmap, SDCA interrupt/function types, Kconfig.
- Integration role: orchestrates firmware/chunk transfer cycles and function reset around SDCA interrupts.
- Risks/study notes: state machine is encoded in bitmask macros and async completions; timeout vs IRQ races are explicitly anticipated by `lock` and delayed work, so implementation review should focus there.
