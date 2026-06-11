## `sources/bpf-next/include/sound/soc_sdw_utils.h`
Purpose: shared SoundWire ASoC machine-driver declarations for codec discovery, endpoint parsing, dailink construction, and per-codec init/exit hooks. Important symbols: `asoc_sdw_codec_info`, `asoc_sdw_dai_info`, `asoc_sdw_mc_private`, quirk bits like `SOC_SDW_CODEC_SPKR`/`SOC_SDW_SIDECAR_AMPS`, and many codec-specific init/rtd-init prototypes; depends on core ASoC and ACPI SoundWire descriptors. Integration role: this is the contract layer between generic SoundWire machine-card code and vendor codec helpers; visible risks are the duplicated `asoc_sdw_prepare()` prototype and heavy quirk/callback coupling that can make configuration errors silent.

## `sources/bpf-next/include/sound/sof.h`
Purpose: top-level SOF host-driver platform description header. Key pieces are firmware/DSP state enums, `sof_loadable_file_profile`, `snd_sof_pdata`, and `sof_dev_desc`, which bind machine tables, IPC flavor, firmware/topology paths, BAR/resource indices, timeouts, and DSP ops; depends on PCI, ASoC, and SOF core structs. Study note: this is the main data model a bus/platform driver fills before instantiating SOF, so mistakes here affect firmware selection, machine probing, and IPC compatibility.

## `sources/bpf-next/include/sound/sof/channel_map.h`
Purpose: ABI definitions for channel transformation maps passed through SOF IPC. Important structs are packed/flex-array `sof_ipc_channel_map` and `sof_ipc_stream_map`, with Q2.30 coefficient arrays and bitmask-driven channel selection; depends on SOF IPC header types from UAPI/internal headers. Integration role: binary layout matters for firmware/userspace interoperability, so any field reordering or padding change is ABI-sensitive.

## `sources/bpf-next/include/sound/sof/control.h`
Purpose: SOF IPC control/event ABI for mixer, enum, switch, and binary controls. Key content: channel-position enum `sof_ipc_chmap`, control type/cmd enums, `sof_ipc_ctrl_data` with unioned flex arrays, and `sof_ipc_comp_event` for DSP-originated notifications; depends on generic SOF headers. Risks/study notes: packed unions plus `num_elems`/`elems_remaining`/`msg_index` mean parsers must validate sizes carefully to avoid malformed control payload handling.

## `sources/bpf-next/include/sound/sof/dai-amd.h`
Purpose: AMD-specific SOF DAI configuration payloads. It defines packed config structs for ACP SSP-like links, ACP DMIC, and ACP SoundWire with rates/channels/TDM info; depends only on `sound/sof/header.h`. Integration role: selected via generic `sof_ipc_dai_config` union, so host and firmware must agree on exact DAI type-to-struct mapping.

## `sources/bpf-next/include/sound/sof/dai-imx.h`
Purpose: NXP i.MX-specific SOF DAI ABI. Important structs are ESAI/SAI configs carrying MCLK/BCLK/FSYNC/TDM parameters and `sof_ipc_dai_micfil_params` for PDM capture; depends on the generic SOF header. Study note: ESAI and SAI layouts are intentionally parallel, which simplifies generic handling but makes it easy to misroute the wrong DAI type if enum selection is wrong.

## `sources/bpf-next/include/sound/sof/dai-intel.h`
Purpose: Intel SOF DAI ABI and SSP/DMIC-specific configuration knobs. Key items are SSP quirk/clock-control macros, `sof_ipc_dai_ssp_params`, HDA/ALH config structs, and rich DMIC global/per-controller structs; depends on `sound/sof/header.h`. Risks: this file is ABI-heavy and bitfield-by-macro driven, so incorrect quirk flags, clock control bits, or DMIC timing values directly change hardware behavior and are hard to debug.

## `sources/bpf-next/include/sound/sof/dai-mediatek.h`
Purpose: MediaTek AFE DAI configuration payload for SOF. It exposes one packed struct `sof_ipc_dai_mtk_afe_params` with channel/rate/format/stream ID plus reserved words; depends on SOF header definitions. Integration role is minimal but ABI-sensitive because it sits inside the generic DAI config union.

## `sources/bpf-next/include/sound/sof/dai.h`
Purpose: generic SOF DAI-format and DAI-config ABI. Important symbols: `SOF_DAI_FMT_*` bus-format/clocking macros, config-stage flags, `enum sof_ipc_dai_type`, packed `sof_ipc_dai_config` with platform-specific union members, and `sof_dai_private_data`; depends on all per-vendor DAI headers. Study notes: this is the dispatch layer tying a DAI type to one union member, so enum/union mismatches or ABI-version confusion are high-risk.

## `sources/bpf-next/include/sound/sof/debug.h`
Purpose: SOF IPC ABI for DSP memory-usage debug reporting. It defines memory-zone enums and packed usage-report structs with flex-array elements; depends on the SOF base header. Integration role: host debug tooling consumes this layout, so `num_elems` and packed sizing must be treated as untrusted firmware data.

## `sources/bpf-next/include/sound/sof/ext_manifest.h`
Purpose: ABI for the unsigned SOF extended firmware manifest read by the host before DSP startup. Key items are version/build macros, manifest/element headers, typed elements for FW version/windows/compiler/debug ABI/config tokens, and `sof_ext_man_config_data`; depends on Linux types/bits and SOF info structs. Risks: this is binary tooling territory, and the manifest is explicitly unsigned, so consumers should treat it as metadata rather than trust anchor material.

## `sources/bpf-next/include/sound/sof/ext_manifest4.h`
Purpose: alternative/extensible manifest format for IPC4-era firmware images. Important structs are `sof_ext_manifest4_hdr`, `sof_man4_fw_binary_header`, `sof_man4_module`, `sof_man4_module_config`, and segment descriptors; depends on UUID definitions. Study note: this file documents the on-disk firmware image layout, so it is central for firmware packers/loaders and highly sensitive to field-size changes.

## `sources/bpf-next/include/sound/sof/header.h`
Purpose: core SOF IPCv3 header and message-ID definitions. It defines global/command type encoding macros, command IDs for topology/PM/component/DAI/stream/probe/trace/debug/test, max mailbox size, and the base packed headers/replies/oops headers; depends on Linux types and SOF ABI UAPI. Integration role: every other SOF IPCv3 header builds on this, so it is the root command namespace and binary framing contract.

## `sources/bpf-next/include/sound/sof/info.h`
Purpose: SOF firmware-ready/version/extended-info ABI. Important symbols are firmware info flags, extended-data type/region enums, `sof_ipc_fw_version`, `sof_ipc_fw_ready`, window descriptors, compiler-version, probe-support, and debug-ABI structs; depends on `header.h` and `stream.h`. Study note: host bring-up logic likely consumes this immediately after boot, making ABI correctness here critical for firmware compatibility checks.

## `sources/bpf-next/include/sound/sof/ipc4/header.h`
Purpose: core SOF IPC4 framing, message taxonomy, audio-format payloads, notification payloads, and module-init extension objects. Important content includes `sof_ipc4_msg`, global/module message enums, extensive bitfield macros, `sof_ipc4_audio_format`, module/base-FW config types, notification structs, and debug-slot constants; depends on Linux types and SOF ABI UAPI. Visible risk: `SOF_IPC4_MOD_EXT_EXTENDED_INIT(x)` references `SOF_IPC4_MOD_EXT_EXTENDED_SHIFT`, which is not defined in this snippet, suggesting either a typo or broken macro path; more generally, many macros are getter/setter-like and naming is easy to misuse.

## `sources/bpf-next/include/sound/sof/pm.h`
Purpose: SOF IPC ABI for power-management context save/restore, core enable, and gating. Key structs are `sof_ipc_pm_ctx_elem`, `sof_ipc_pm_ctx`, `sof_ipc_pm_core_config`, and `sof_ipc_pm_gate`; depends on the SOF base header and host-buffer type. Integration role: firmware suspend/resume plumbing depends on the packed layout and `num_elems` semantics being handled consistently.

## `sources/bpf-next/include/sound/sof/stream.h`
Purpose: SOF stream/PCM parameter and position-report ABI. Important items are rate-mask macros, frame/buffer/direction enums, `sof_ipc_host_buffer`, `sof_ipc_stream_params`, `sof_ipc_pcm_params(_reply)`, `sof_ipc_stream`, and timestamp/position structures; depends on `header.h`. Risks/study notes: this is another core binary boundary with packed structs, flex `ext_data`, and many timestamp-validity flags that host code must interpret carefully.

## `sources/bpf-next/include/sound/sof/topology.h`
Purpose: SOF topology/component/pipeline creation ABI. It defines component types, memory capability flags, generic component/config structs, host/DAI/mixer/volume/SRC/ASRC/tone/process payloads, free/reply messages, pipeline creation/connect/ready structs, and event enums; depends on the SOF base header. Integration role: topology loaders serialize these structures to firmware, so this file is the schema for pipeline construction and strongly ABI-bound.

## `sources/bpf-next/include/sound/sof/trace.h`
Purpose: SOF trace DMA, runtime trace-filter, and panic-info ABI. Important symbols are deprecated/new trace DMA config structs, filter element/update structs, panic magic/code macros, and `sof_ipc_panic_info`; depends on SOF base and stream headers. Study note: both old and extended trace DMA formats are present, so callers must choose by ABI level and not assume a single trace payload format.

## `sources/bpf-next/include/sound/sof/xtensa.h`
Purpose: Xtensa-specific DSP oops dump layout for SOF. It wraps generic arch/platform oops headers and then lists Xtensa exception/state registers plus trailing AR register data; depends on the SOF base header. Integration role: crash dump decoders need this exact layout to interpret firmware panic/oops payloads.

## `sources/bpf-next/include/sound/soundfont.h`
Purpose: internal ALSA soundfont memory/object model and loader API. Key structs are linked-list `snd_sf_zone`, `snd_sf_sample`, `snd_soundfont`, callback hooks in `snd_sf_callback`, and global manager `snd_sf_list`; depends on soundfont info and util-memory helpers. Risks: concurrency is explicit via mutex/spinlock/guard macros, and preset/sample lifetime accounting (`counter`, locked timestamps) looks subtle enough that misuse could cause stale-zone or memory-management bugs.

## `sources/bpf-next/include/sound/spear_dma.h`
Purpose: tiny platform-data carrier for SPEAr DMA slave configuration. It exposes `spear_dma_data` with opaque data pointer, DMA address, max burst, and bus width; depends on DMAEngine types. Integration role is straightforward: board/platform code passes these fields into audio drivers.

## `sources/bpf-next/include/sound/spear_spdif.h`
Purpose: SPEAr SPDIF platform-data contract. It provides DMA params plus callback hooks for DMA-channel filtering and peripheral reset; depends implicitly on DMA channel types. Study note: callback-driven platform data means probe behavior can vary significantly by board without changes in the core driver.

## `sources/bpf-next/include/sound/sta32x.h`
Purpose: platform-data/config constants for the STA32x ASoC codec driver. It defines output configuration/mapping constants and `sta32x_platform_data` with timing/thermal/fault/power feature bitfields. Integration role: board files or firmware describe static amplifier wiring and protection behavior here; wrong bits can materially alter speaker protection logic.

## `sources/bpf-next/include/sound/sta350.h`
Purpose: similar platform-data header for STA350 codecs, with a somewhat richer feature set than STA32x. Important items are output config/mapping constants, fault/power mode enums, and `sta350_platform_data` with many boolean feature bitfields. Study note: the large number of one-bit policy flags suggests configuration combinatorics and hardware-specific validation matter.

## `sources/bpf-next/include/sound/tas2552-plat.h`
Purpose: minimal TAS2552 platform-data definition. It only declares `tas2552_platform_data` with an `enable_gpio`. Integration role is simple board wiring description; the small surface implies most policy is in the driver rather than pdata.

## `sources/bpf-next/include/sound/tas2563-tlv.h`
Purpose: TI TAS2563 mixer TLV metadata and digital-volume lookup table. Important symbols are `tas2563_dvc_tlv` and the large `tas2563_dvc_table` containing fixed-point gain coefficients; it depends on ALSA TLV declaration macros being in scope. Study note: this is control-surface data rather than logic, but table ordering/index semantics must align exactly with the driver’s mixer range.

## `sources/bpf-next/include/sound/tas2770-tlv.h`
Purpose: TLV metadata for TAS2770 HDA smart-amp controls. It defines register-address macros and two simple dB-scale TLVs for DVC and amp level; depends on `TASDEVICE_REG` from the common TAS device header. Integration role: used to expose sane ALSA control dB mappings without embedding tables.

## `sources/bpf-next/include/sound/tas2781-comlib-i2c.h`
Purpose: I2C-side helper API for the TAS2563/TAS2781 common library. It exposes lifecycle, reset, init, channel switching, register-update, and mixer-volume helper prototypes around `tasdevice_priv`; dependencies are on types defined elsewhere in the TAS stack and ALSA controls. Study note: this header is glue between transport-specific code and the shared TAS device core.

## `sources/bpf-next/include/sound/tas2781-dsp.h`
Purpose: TI DSP/RCA firmware container schema and parser API for TAS27xx/TAS25xx smart amps. Important content includes device/config/version constants, firmware/program/config/calibration/block structs, RCA image structs, firmware-state enums, and parser/select/load function prototypes; depends on generic kernel firmware/device types and TAS common code. Risks: binary parser structures are complex and pointer-rich, making validation and lifetime management critical; there is also a duplicated `tasdevice_dsp_remove()` prototype in the visible snippet.

## `sources/bpf-next/include/sound/tas2781-tlv.h`
Purpose: TLV dB-scale definitions for TAS2781 controls. It exports `tas2781_dvc_tlv` and `tas2781_amp_tlv`; integration is identical in style to other TI smart-amp TLV headers. Study note: lightweight header, but control scale values must match hardware register interpretation.

## `sources/bpf-next/include/sound/tas2781.h`
Purpose: main common-device header for TAS2563/TAS2781-class smart amplifiers. Key items are register-address macros, supported PCM rates/formats, device/chip enums, per-device/runtime structs (`tasdevice`, `tasdevice_priv`, calibration state), and low-level function-pointer hooks for parsing, I/O, and block loading; it includes `tas2781-dsp.h`. Risks/study notes: this is the central shared state object for the family, with many function pointers and firmware/calibration paths; the optional acoustic-tuning bridge is explicitly called out as risky because it exposes direct register access.

## `sources/bpf-next/include/sound/tas2x20-tlv.h`
Purpose: TLV metadata and coefficient table for TAS2x20/TAS2118 HDA smart amps. Important symbols are register macros, dB-scale TLVs, and a large fixed-point DVC table; depends on the common TAS register macro. Integration role mirrors the TAS2563 table header, with the same risk that mixer index/value mapping must stay aligned with the driver.

## `sources/bpf-next/include/sound/tas5086.h`
Purpose: tiny constant header for TAS5086 clock indices. It defines `TAS5086_CLK_IDX_MCLK` and `TAS5086_CLK_IDX_SCLK` only. Integration role: simple symbolic names for driver clock selection paths.

## `sources/bpf-next/include/sound/tas5825-tlv.h`
Purpose: TLV dB-scale definitions for TAS5825 HDA smart-amp controls. It provides register macros plus DVC/amp TLVs with negative dB ranges; depends on the common TAS register macro and ALSA TLV helpers. Study note: no tables here, so conversion is likely linear enough for macro-declared scales.

## `sources/bpf-next/include/sound/tea6330t.h`
Purpose: function declarations for TEA6330T mixer/fader detection and restore logic. It depends on ALSA’s legacy sound I2C support and exposes detect/update/restore entry points. Integration role: a small helper interface for car-radio style mixer hardware.

## `sources/bpf-next/include/sound/timer.h`
Purpose: ALSA timer core internal API and object model. Important symbols are timer hardware/instance flags, `snd_timer_hardware`, `snd_timer`, `snd_timer_instance`, and registration/open/start/interrupt APIs; depends on `sound/asound.h` and interrupts. Risks/study notes: this is concurrency-heavy infrastructure with multiple instance lists, callbacks, and fast/workqueue modes, so ordering and locking semantics are central when reading implementations.

## `sources/bpf-next/include/sound/tlv.h`
Purpose: thin in-kernel compatibility wrapper over UAPI TLV macros. It aliases legacy `TLV_*` names to `SNDRV_CTL_TLVD_*` definitions and keeps an older `TLV_DB_RANGE_HEAD()` helper. Integration role: preserves source compatibility for older ALSA control code; the note in comments flags `TLV_DB_RANGE_HEAD()` as historical/obsolete.

## `sources/bpf-next/include/sound/tlv320aic32x4.h`
Purpose: platform-data and GPIO/power-route constants for TI TLV320AIC32x4 codecs. Important items are power/mic-PGA route flags, MFP GPIO configuration macros, and `aic32x4_setup_data`. Study note: this is classic board-configuration data, with symbolic bit values meant to map directly to codec register programming.

## `sources/bpf-next/include/sound/ump.h`
Purpose: ALSA Universal MIDI Packet endpoint/block/core API and protocol helpers. Key pieces are `snd_ump_endpoint`, `snd_ump_group`, `snd_ump_block`, driver/sequencer ops tables, endpoint/block constructor and receive/transmit APIs, UMP message/stream enums, and many inline bit-extraction helpers; depends on rawmidi and optional legacy/sequencer configs. Risks: this is a cross-subsystem bridge spanning raw UMP, legacy MIDI emulation, and sequencer integration, so state transitions around stream parsing/protocol switching are a prime study area.

## `sources/bpf-next/include/sound/ump_convert.h`
Purpose: conversion context/API between legacy MIDI byte streams/control messages and UMP packets. Important structs are `ump_cvt_to_ump_bank` and `ump_cvt_to_ump`, plus convert/reset helpers; depends on `ump_msg.h`. Integration role: this is the stateful adapter that makes legacy rawmidi compatibility possible for UMP endpoints.

## `sources/bpf-next/include/sound/ump_msg.h`
Purpose: message-format definitions for UMP MIDI1/MIDI2/System/Stream packets. It enumerates status/controller codes and provides packed big-/little-endian-aware structs/unions for 32/64/128-bit message layouts; it is self-contained and ABI-like. Risks/study notes: packed bitfields are compiler/endian sensitive by nature, so any code using these structs must be careful about portability assumptions and may prefer raw-word helpers in hot paths.

## `sources/bpf-next/include/sound/util_mem.h`
Purpose: generic ALSA memory-block allocator API used by soundcard-local memory managers. It defines `snd_util_memblk`, `snd_util_memhdr`, an arg-pointer helper macro, and locked/unlocked alloc/free APIs; depends on mutex/list infrastructure. Integration role: shared utility for drivers that manage device memory pools rather than normal kernel heap allocations.

## `sources/bpf-next/include/sound/vx_core.h`
Purpose: core internal API/state for Digigram VX-family audio drivers. Important content includes command/status transport structs, `vx_pipe`, low-level `snd_vx_ops`, hardware descriptors, the large `vx_core` state object, firmware/IRQ/PCM/mixer/clock/PM APIs, register indices, DSP IRQ codes, and many hardware constants; depends on PCM/HWDEP/interrupt support. Risks: large hardware-facing surface with function-pointer backends, firmware loading, pseudo-DMA, and register-level protocol makes this a high-complexity driver core worth reading alongside implementations.

## `sources/bpf-next/include/sound/wavefront.h`
Purpose: comprehensive legacy WaveFront synth/patch/sample command and file-format definitions. It defines command opcodes, slot/sample/program limits, WavePatch file structs (`wf_patch`, `wf_program`, `wf_sample`, `wf_alias`, drums, multisamples), control IO structs, FX control requests, and many helper macros; mostly self-contained. Risks/study notes: this is old hardware ABI/file-format territory with packed/bitfield-heavy structs, endianness comments, and unusual channel-selection hacks, so correctness depends on strict adherence to documented binary layout.

## `sources/bpf-next/include/sound/wm0010.h`
Purpose: minimal platform-data header for the WM0010 DSP driver. It only exposes `wm0010_pdata` with `irq_flags`. Integration role is straightforward board IRQ configuration.

## `sources/bpf-next/include/sound/wm2000.h`
Purpose: platform-data for WM2000 voice-processing hardware. It defines `wm2000_platform_data` with a firmware/image filename and a one-bit speech-enhancement disable flag. Study note: board-specific image selection is the primary configuration surface here.

## `sources/bpf-next/include/sound/wm2200.h`
Purpose: platform-data and small enums for WM2200 codec input/DMIC/micbias configuration. Important items are GPIO/micbias constants, enums for input mode and supply selection, `wm2200_micbias`, and `wm2200_pdata` with IRQ flags, GPIO defaults, input modes, and micbias configs. Integration role: a board description schema for probe-time hardware setup.

## `sources/bpf-next/include/sound/wm5100.h`
Purpose: WM5100 platform-data schema. It defines input/DMIC/mic-detect enums, `wm5100_jack_mode`, `WM5100_GPIO_SET`, and `wm5100_pdata` with jack modes, input modes, DMIC supplies, and GPIO defaults. Study note: this file mostly encodes analog front-end and jack-detect wiring policy.

## `sources/bpf-next/include/sound/wm8903.h`
Purpose: WM8903 platform-data plus many symbolic register-field definitions for mic detect and GPIO control. Key content is a large set of `WM8903_*` masks/shifts and `wm8903_platform_data` for IRQ polarity, mic-detect config/delay, GPIO base, and default GPIO register values. Integration role: board code can pre-bake register programming here, so the register-field constants double as documentation for pdata consumers.

## `sources/bpf-next/include/sound/wm8904.h`
Purpose: WM8904 platform-data and register-field definitions, including optional DRC and ReTune Mobile configuration blobs. Important items are mic/GPIO field macros, `wm8904_drc_cfg`, `wm8904_retune_mobile_cfg`, and `wm8904_pdata` containing arrays of DSP tuning presets plus GPIO/mic configs. Risks/study notes: this mixes static board wiring with downloadable signal-processing profiles, so rate/profile matching matters.

## `sources/bpf-next/include/sound/wm8955.h`
Purpose: minimal WM8955 platform-data header. It exposes `wm8955_pdata` with two one-bit options for OUT2 speaker routing and differential MONOIN mode. Integration role is small and purely board-specific.

## `sources/bpf-next/include/sound/wm8960.h`
Purpose: WM8960 platform-data for headphone detect and GPIO/LRCLK wiring. Important items are discharge-resistor constants and `wm8960_data` fields for capless mode, shared LRCLK, headphone-detect register settings, and GPIO config. Study note: comments precisely map array elements to codec registers, so implementations likely consume these arrays positionally.

## `sources/bpf-next/include/sound/wm8962.h`
Purpose: WM8962 platform-data schema and GPIO function constants. It defines `WM8962_MAX_GPIO`, `WM8962_GPIO_SET`, GPIO function IDs, and `wm8962_pdata` with clock, GPIO defaults, mic config, IRQ polarity, mono speaker, and DC-measure flags. Integration role: probe-time hardware description for a fairly featureful codec.

## `sources/bpf-next/include/sound/wm8993.h`
Purpose: WM8993 platform-data including ReTune Mobile EQ presets. Key structs are `wm8993_retune_mobile_setting` and `wm8993_platform_data`, which carry retune configs plus lineout/micbias/jack-detect policy bits and delays. Study note: small but combines analog wiring and DSP tuning choices in one board-supplied object.

## `sources/bpf-next/include/sound/wm8996.h`
Purpose: WM8996 platform-data and input-mode enum definitions. Important items are `wm8996_inmode`, `wm8996_retune_mobile_config`, `WM8996_SET_DEFAULT`, and `wm8996_pdata` containing IRQ flags, mic detect defaults, input modes, speaker-mute sequencing, GPIO defaults, and retune profiles. Integration role: another board/DSP tuning description contract.

## `sources/bpf-next/include/sound/wm9081.h`
Purpose: WM9081 platform-data with optional retune settings. It defines `wm9081_retune_mobile_setting` and `wm9081_pdata` with IRQ polarity/mode and retune config arrays. Study note: the primary nontrivial content is the rate-keyed tuning table schema.

## `sources/bpf-next/include/sound/wm9090.h`
Purpose: WM9090 platform-data for analog input mode and AGC. It exposes `wm9090_platform_data` with differential-line-input bits and AGC enable/register values. Risk: the comment explicitly warns incorrect AGC runtime configuration could damage hardware, so implementations should treat these fields conservatively.

## `sources/bpf-next/include/sound/wss.h`
Purpose: core internal API/state for WSS/CS4231-family ALSA drivers. Important content includes hardware/mode enums, the big `snd_wss` state struct, create/PCM/timer/mixer/interrupt APIs, and kcontrol-constructor macros plus single/double get/put/info helpers; depends on control, PCM, timer, and CS4231 register headers. Study note: this is classic mature driver infrastructure with hardware variants, shared-resource flags, and mixer helper macros, making it a useful entry point for CS423x-compatible implementations.
