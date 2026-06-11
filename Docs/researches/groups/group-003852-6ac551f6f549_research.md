## `sources/bpf-next/include/sound/sdca_function.h`
- Purpose: master SDCA data-model header for parsing and representing one SoundWire Device Class Audio function. It defines spec-derived enums for function types, entity types, controls, terminal/connector/channel semantics, plus core containers such as `sdca_control`, `sdca_entity`, `sdca_cluster`, `sdca_fdl_data`, and top-level `sdca_function_data`.
- Important symbols/config: hard caps such as `SDCA_MAX_ENTITY_COUNT`, `SDCA_MAX_CLUSTER_COUNT`, `SDCA_MAX_CHANNEL_COUNT`, `SDCA_MAX_DELAY_COUNT`, `SDCA_MAX_AFFECTED_COUNT`; control identity helpers `SDCA_CTL_TYPE()` and `SDCA_CTL_TYPE_S()`; inline range helpers `sdca_range()` and `sdca_range_search()`; exported lookup/parse APIs like `sdca_parse_function()`, `sdca_selector_find_control()`, and `sdca_id_find_cluster()`.
- Dependencies/integration/risk: depends on Linux types/HID and forward-declared device/ACPI/SoundWire-facing types; intended to be consumed by parser, regmap, interrupt, UMP, HID, and jack layers. Risks are mostly ABI/model drift: this header mirrors many SDCA spec tables, uses many numeric enums and string-name macros that must stay synchronized, and visibly references `SDCA_MAX_FUNCTION_COUNT` without defining it here, so consumers rely on external context.

## `sources/bpf-next/include/sound/sdca_hid.h`
- Purpose: optional SDCA HID integration surface, exposing `sdca_add_hid_device()` and `sdca_hid_process_report()` for HIDE entities.
- Important symbols/config: build gate is `CONFIG_SND_SOC_SDCA_HID`; when disabled, both APIs compile to trivial inline stubs returning `0`.
- Dependencies/integration/risk: integrates SDCA entities/interrupts with HID creation/report handling while keeping non-HID builds link-clean. Study note: callers can invoke these functions unconditionally, but a `0` return may mean “feature compiled out,” not that any HID work happened.

## `sources/bpf-next/include/sound/sdca_interrupts.h`
- Purpose: SDCA interrupt bookkeeping and population API on top of regmap IRQ support.
- Important symbols/config: `SDCA_MAX_INTERRUPTS` is `31` because the top bit is reserved; `struct sdca_interrupt` stores per-line metadata including device/function regmaps, owning component/function/entity/control, private data, and allocated IRQ number; `struct sdca_interrupt_info` owns the `regmap_irq_chip`, `irq_data`, fixed interrupt array, and `irq_lock`.
- Dependencies/integration/risk: depends on `linux/interrupt.h`, `linux/mutex.h`, and `linux/regmap.h`; integrates function parsing output with ASoC components and early/runtime IRQ population via `sdca_irq_populate_early()`, `sdca_irq_populate()`, enable/disable, and cleanup helpers. Risk centers on shared mutable interrupt metadata across functions, so lock discipline and correct early-vs-late population order matter.

## `sources/bpf-next/include/sound/sdca_jack.h`
- Purpose: jack-detection support for SDCA interrupt handlers.
- Important symbols/config: `struct jack_state` persists the ALSA control and `snd_soc_jack` pointer across interrupts; exported helpers are `sdca_jack_alloc_state()`, `sdca_jack_process()`, `sdca_jack_set_jack()`, and `sdca_jack_report()`.
- Dependencies/integration/risk: integrates SDCA interrupt objects with ASoC jack reporting and likely GE/terminal state changes. Risk is that the header only exposes the small state carrier, so lifetime and ownership of `kctl`/`jack` are external and must outlive interrupt use.

## `sources/bpf-next/include/sound/sdca_regmap.h`
- Purpose: SDCA-aware regmap policy/query API.
- Important symbols/config: per-register predicates `sdca_regmap_readable()`, `sdca_regmap_writeable()`, `sdca_regmap_volatile()`, `sdca_regmap_deferrable()`, and `sdca_regmap_mbq_size()`; constant/default/init population and write helpers.
- Dependencies/integration/risk: consumes parsed `sdca_function_data` to derive regmap behavior and initial programming, bridging the spec model in `sdca_function.h` to Linux regmap setup. Study note: the split between constants, defaults, and init writes suggests three distinct programming phases that drivers must not conflate.

## `sources/bpf-next/include/sound/sdca_ump.h`
- Purpose: API for SDCA UMP-style message ownership and buffered message transfer.
- Important symbols/config: owner handoff helpers `sdca_ump_get_owner_host()` and `sdca_ump_set_owner_device()`; message transport helpers `sdca_ump_read_message()` and `sdca_ump_write_message()` parameterized by offset/length selector controls; timeout helpers operate on `struct delayed_work`.
- Dependencies/integration/risk: sits between function/entity/control metadata and regmap-backed mailbox/message buffers. Risk is protocol sequencing: ownership, offsets, lengths, and timeout handling must align with the control tables in `sdca_function.h` or message exchange will race or corrupt state.

## `sources/bpf-next/include/sound/sdw.h`
- Purpose: tiny ALSA-to-SoundWire helper header.
- Important symbols/config: the only implementation is `snd_sdw_params_to_config()`, which maps PCM `hw_params` into `sdw_stream_config` and `sdw_port_config` by copying rate/channel/bit-width, deriving `SDW_DATA_DIR_RX/TX` from playback/capture, and setting `ch_mask = GENMASK(ch_count - 1, 0)`.
- Dependencies/integration/risk: depends on SoundWire core and ALSA PCM headers; intended as a convenience helper for simple SoundWire stream setup. Study note: it deliberately leaves the port number unset and only covers a basic mapping, so complex drivers still need manual configuration.

## `sources/bpf-next/include/sound/seq_device.h`
- Purpose: ALSA sequencer device/driver registration layer.
- Important symbols/config: `struct snd_seq_device` embeds a `struct device` plus card/device/id/name/driver_data/private_data; `struct snd_seq_driver` wraps `probe`/`remove`, embedded `device_driver`, `id`, and `argsize`; helpers include `snd_seq_device_new()`, driver register/unregister, `module_snd_seq_driver()`, and `SNDRV_SEQ_DEVICE_ARGPTR()`.
- Dependencies/integration/risk: integrates sequencer-side logical devices into Linux driver core. Risk is ownership/lifetime: `driver_data`, `private_data`, and `private_free` split responsibility between the driver and caller, so teardown must match allocation strategy.

## `sources/bpf-next/include/sound/seq_kernel.h`
- Purpose: main in-kernel ALSA sequencer API surface.
- Important symbols/config: global limits such as `SNDRV_SEQ_MAX_QUEUES`, `SNDRV_SEQ_MAX_CLIENTS`, `SNDRV_SEQ_MAX_PORTS`, `SNDRV_SEQ_MAX_EVENTS`, and `SNDRV_SEQ_MAX_HOPS`; `struct snd_seq_port_callback` defines subscribe/use/event_input hooks; kernel-client APIs create/delete clients, enqueue/dispatch/control events; inline `snd_seq_event_packet_size()` switches to `snd_seq_ump_event` for UMP events.
- Dependencies/integration/risk: used by kernel sequencer clients and ports, plus OSS emulation/autoload. Risks include event-size handling for mixed classic/UMP traffic, hop-limit enforcement, and callback reentrancy in `event_input`.

## `sources/bpf-next/include/sound/seq_midi_emul.h`
- Purpose: MIDI channel-state emulation helpers for sequencer clients that do not natively understand MIDI state.
- Important symbols/config: `struct snd_midi_channel` tracks per-channel program, pitchbend, controls, notes, GM RPNs, and mode flags; `struct snd_midi_channel_set` groups channels per port; `struct snd_midi_op` is the driver callback vtable; many macros alias `control[]` indexes and compose coarse/fine pairs such as `SNDRV_GM_VOLUME()`.
- Dependencies/integration/risk: depends on `seq_kernel.h` and is fed by sequencer events via `snd_midi_process_event()`. Risks are statefulness and legacy protocol quirks: GS/XG/GM mode handling, NRPN/RPN interpretation, and note/control arrays all require callers to preserve channel-set lifetime correctly.

## `sources/bpf-next/include/sound/seq_midi_event.h`
- Purpose: byte-stream to `snd_seq_event` encoder/decoder state.
- Important symbols/config: `struct snd_midi_event` holds queue length, parser state, running-status flags, buffer allocation, and a spinlock; APIs allocate/free, reset encode/decode state, disable status use, encode one byte into an event, and decode one event into bytes; `MAX_MIDI_EVENT_BUF` is `256`.
- Dependencies/integration/risk: integrates raw MIDI byte I/O with sequencer event transport. Study note: running-status handling (`lastcmd`, `nostat`) is central; parser reset and lock use matter when the same parser instance crosses execution contexts.

## `sources/bpf-next/include/sound/seq_oss.h`
- Purpose: OSS-sequencer compatibility interface.
- Important symbols/config: `struct snd_seq_oss_arg` carries open context, port address, mode, and event-passing policy; `struct snd_seq_oss_callback` exposes open/close/ioctl/load_patch/reset/raw_event hooks; flags define file modes, sequencer modes, event-passing behavior, default control rate, and max queue length; `struct snd_seq_oss_reg` packages registration data.
- Dependencies/integration/risk: bridges legacy OSS semantics onto ALSA sequencer infrastructure. Risk is mostly behavioral compatibility: callbacks must understand old OSS notions such as patch loading and raw event delivery, which differ from native ALSA models.

## `sources/bpf-next/include/sound/seq_oss_legacy.h`
- Purpose: tiny legacy compatibility shim around old OSS soundcard definitions.
- Important symbols/config: includes `<linux/soundcard.h>` and defines `SAMPLE_TYPE_AWE32` as `0x20` if absent.
- Dependencies/integration/risk: this is purely a compatibility header for old codepaths. Study note: its presence signals remaining build-time dependence on historical OSS token names.

## `sources/bpf-next/include/sound/seq_virmidi.h`
- Purpose: virtual raw-MIDI device layer backed by sequencer routing.
- Important symbols/config: per-open `struct snd_virmidi` stores parser, pending event, substream, work item, sequencer client/port, and mode; shared `struct snd_virmidi_dev` stores card/rawmidi, mode, attached client/port, flags, file lists, and locking; modes are `SNDRV_VIRMIDI_SEQ_ATTACH` and `SNDRV_VIRMIDI_SEQ_DISPATCH`.
- Dependencies/integration/risk: combines rawmidi, sequencer event coding, workqueues, and file list management. Risk areas are concurrency and routing semantics: attach mode expects an external sequencer port, dispatch mode creates its own port, and both share mutable open-instance lists.

## `sources/bpf-next/include/sound/sh_dac_audio.h`
- Purpose: platform-data contract for the SH DAC audio platform device.
- Important symbols/config: `struct dac_audio_pdata` exposes `buffer_size`, `channel`, and board-provided `start()` / `stop()` callbacks.
- Dependencies/integration/risk: classic board-file style integration rather than DT/ACPI discovery. Risk is that platform data is fixed and non-self-describing, so callers must match driver expectations exactly.

## `sources/bpf-next/include/sound/sh_fsi.h`
- Purpose: platform-data definitions for Renesas SH FSI audio.
- Important symbols/config: flags `SH_FSI_FMT_SPDIF`, `SH_FSI_ENABLE_STREAM_MODE`, and `SH_FSI_CLK_CPG`; `struct sh_fsi_port_info` carries per-port flags and tx/rx IDs; `struct sh_fsi_platform_info` contains ports A and B.
- Dependencies/integration/risk: depends on clocks and ASoC headers and is intended for platform code supplying static hardware description. Study note: the meaning of flags is compact and hardware-specific, so board files must treat them as ABI.

## `sources/bpf-next/include/sound/simple_card.h`
- Purpose: simple-card legacy configuration wrapper around `simple_card_utils`.
- Important symbols/config: `struct simple_util_info` bundles card/component names, `daifmt`, and `simple_util_dai` descriptions for CPU and codec sides.
- Dependencies/integration/risk: integrates with generic simple-card utilities and ASoC card assembly. Risk is minimal here; the structure is just a higher-level config carrier and depends on utils for all real behavior.

## `sources/bpf-next/include/sound/simple_card_utils.h`
- Purpose: main helper header for simple-card and graph-card style machine drivers.
- Important symbols/config: core structs are `simple_util_dai`, `simple_util_data`, `simple_util_jack`, `simple_util_priv`, and `link_info`; there are many array/iterator macros for traversing CPUs/codecs/platforms/codec_conf; parse/init/runtime APIs cover DAI format, clocks, TDM, routing/widgets/pin-switches, jacks, convert parameters, graph parsing, startup/shutdown/hw_params, and removal; DEBUG-only helpers dump parsed topology.
- Dependencies/integration/risk: depends on clocks, DT graph data, GPIOs, and ASoC card/link objects; it is the infrastructure behind many low-code machine drivers. Risks are index arithmetic and ownership complexity, especially because `simple_util_priv` aggregates cards, links, DAIs, codec conf, aux jacks, and parsed properties into parallel arrays.

## `sources/bpf-next/include/sound/snd_wavefront.h`
- Purpose: low-level ALSA header for the legacy Turtle Beach WaveFront/ICS2115 hardware family.
- Important symbols/config: `_snd_wavefront_midi`, `_snd_wavefront`, and `_snd_wavefront_card` model MIDI, synth, FX, IRQ, PnP, memory, and sample/program state; the header defines many direct I/O port offsets/macros and exports rawmidi ops plus synth/FX start/detect/ioctl/open/release entry points.
- Dependencies/integration/risk: depends on MPU401, hwdep, rawmidi, and the user-visible wavefront header; integrates direct ISA/PnP hardware control with ALSA MIDI and hwdep interfaces. Risks are high because the interface exposes raw port layout, timer/IRQ state, legacy status arrays, and mutable hardware flags that are easy to race.

## `sources/bpf-next/include/sound/soc-acpi-intel-match.h`
- Purpose: extern declarations for Intel ASoC ACPI machine-match tables across generations and buses.
- Important symbols/config: exported arrays cover Broadwell through NVL, with separate SoundWire-specific machine tables and a generic HDA machine table.
- Dependencies/integration/risk: this header is a lookup surface used by machine-selection code, not an implementation. Study note: the comment explicitly says these tables are not `const` because fields may be patched at runtime for pdata or machine ops.

## `sources/bpf-next/include/sound/soc-acpi-intel-ssp-common.h`
- Purpose: shared Intel SSP/I2S ACPI codec/amp detection metadata.
- Important symbols/config: defines ACPI HID strings for common Cirrus/Dialog/Everest/Maxim/Nuvoton/Realtek/TI parts; `enum snd_soc_acpi_intel_codec` classifies headphone codecs and speaker amps; helper APIs detect codec/amp type and map enum values to codec names or topology suffixes.
- Dependencies/integration/risk: used by Intel machine-selection and topology-name generation logic. Risk is enum/HID drift: detection code and suffix/name mapping must stay aligned with this enum ordering.

## `sources/bpf-next/include/sound/soc-acpi.h`
- Purpose: generic ASoC ACPI machine-description and ACPI/SoundWire discovery header.
- Important symbols/config: key structures are `snd_soc_acpi_package_context`, `snd_soc_acpi_mach_params`, `snd_soc_acpi_endpoint`, `snd_soc_acpi_adr_device`, `snd_soc_acpi_link_adr`, `snd_soc_acpi_mach`, and `snd_soc_acpi_codecs`; quirk bits such as `SND_SOC_ACPI_TPLG_INTEL_SSP_NUMBER`, `..._DMIC_NUMBER`, `..._AMP_NAME`, and `..._CODEC_NAME` drive topology filename selection; ACPI-disabled builds get inline NULL/false stubs.
- Dependencies/integration/risk: ties ACPI IDs, optional `_ADR` endpoint/link descriptions, SOF topology naming, quirk callbacks, and SoundWire slave discovery into one machine-selection contract. Study note: `snd_soc_acpi_mach` is the central object, and many fields are optional, so callers must respect the presence or absence of quirk callbacks, topology split callbacks, and SSID/link metadata.

## `sources/bpf-next/include/sound/soc-card.h`
- Purpose: convenience API around `struct snd_soc_card`.
- Important symbols/config: nested mutex helpers distinguish root vs runtime lock subclasses; exported helpers cover jack creation, card PM hooks, probe/remove, bias level transitions, dynamic DAI-link add/remove, PCI SSID set/get, drvdata storage, and codec-DAI lookup by name.
- Dependencies/integration/risk: depends on the main ASoC card type from `soc.h`; used by machine drivers and core code to keep locking and helper semantics consistent. Risk note: `snd_soc_card_get_codec_dai()` only inspects codec index 0 on each runtime, so it is not a general multi-codec search.

## `sources/bpf-next/include/sound/soc-component.h`
- Purpose: full ASoC component-driver contract and component runtime object.
- Important symbols/config: `snd_soc_component_driver` collects controls/DAPM assets, probe/remove/suspend/resume hooks, register I/O callbacks, PCM/compress ops, sysclk/pll/jack/bias callbacks, DT translators, ordering knobs, trigger ordering, module-ref policy, and topology-related flags; `snd_soc_component` stores driver, device/card linkage, DAI list, regmap, DAPM pointer, dynamic object list, debugfs info, and temporary internal markers.
- Dependencies/integration/risk: this is the abstraction layer between device drivers and the ASoC core, sitting above DAIs and below cards/runtimes. Risks are lifecycle and rollback complexity: open/hw_params/trigger/compress/module-ref paths are explicitly exposed, and the comment warns that several fields are temporary internals drivers must not depend on.

## `sources/bpf-next/include/sound/soc-dai.h`
- Purpose: Digital Audio Interface API, constants, runtime structs, and callbacks.
- Important symbols/config: defines DAI format aliases, possible-format bitmaps, TDM idle modes, clock gating/polarity/provider encodings, `snd_soc_dai_ops`, `snd_soc_cdai_ops`, `snd_soc_dai_driver`, `snd_soc_dai_stream`, and runtime `snd_soc_dai`; exports configuration APIs for sysclk/pll/tdm/channel-map/format/mute/stream association and PCM/compress lifecycle.
- Dependencies/integration/risk: used by both CPU and codec DAIs and by core runtime orchestration. Study note: format/provider semantics are codec-relative and the header also introduces separate “possible format” bitmaps, so it is easy to mix literal `SND_SOC_DAIFMT_*` values with capability masks if not careful.

## `sources/bpf-next/include/sound/soc-dapm.h`
- Purpose: Dynamic Audio Power Management object model, declaration macros, and control/routing APIs.
- Important symbols/config: huge macro family for declaring widgets (`SND_SOC_DAPM_*`), path-domain mixers/muxes/supplies, stream widgets, event widgets, and DAPM kcontrols; core structs are `snd_soc_dapm_route`, `snd_soc_dapm_path`, `snd_soc_dapm_widget`, `snd_soc_dapm_widget_list`, and `snd_soc_dapm_context`; enums cover bias levels, widget types, directions, and event flags.
- Dependencies/integration/risk: underpins graph-based power sequencing across cards, components, DAIs, and controls. Risks are graph correctness and event ordering: widget names, edge directions, event flags, and supply semantics all affect whether paths power up/down correctly, and failures can be subtle rather than compile-time visible.

## `sources/bpf-next/include/sound/soc-dpcm.h`
- Purpose: Dynamic PCM FE/BE linkage state machine and helper API.
- Important symbols/config: enums define update origin, link state, runtime PCM state, and trigger ordering; `struct snd_soc_dpcm` links one FE runtime to one BE runtime; `struct snd_soc_dpcm_runtime` tracks BE/FE client lists, users, stored `hw_params`, state, pending trigger, and pause/start counts; macros iterate FE/BE relationships.
- Dependencies/integration/risk: integrates DAPM-derived paths with runtime FE/BE activation, hw_params propagation, and trigger sequencing. Risk is state-machine fragility: the header exposes many rollback/unwind helpers, and there is a visible prototype typo `int dpcm_be_dai_hw_params(struct snd_soc_pcm_runtime *fe, int tream);` that reminds you this surface is easy to misuse.

## `sources/bpf-next/include/sound/soc-jack.h`
- Purpose: ASoC jack abstraction, including pins, voltage zones, and GPIO-backed detection.
- Important symbols/config: `snd_soc_jack_pin`, `snd_soc_jack_zone`, `snd_soc_jack_gpio`, and `snd_soc_jack` hold reporting state, DAPM pin mappings, voltage classification, delayed GPIO work, and notifier chains; helpers report status, add pins/zones/notifiers/GPIOs, and derive jack type from micbias voltage.
- Dependencies/integration/risk: bridges hardware detection callbacks/GPIOs into ALSA jack state and DAPM pin toggling; non-GPIOLIB builds receive no-op GPIO helpers. Risk is semantic rather than structural: debounce, inversion, wake, and custom `jack_status_check()` behavior all live in caller-supplied data.

## `sources/bpf-next/include/sound/soc-link.h`
- Purpose: internal ASoC link-operation declarations for PCM and compressed streams.
- Important symbols/config: exposes init/exit, startup/shutdown, prepare, hw_params/hw_free, trigger, and compressed-stream startup/shutdown/set_params helpers for `snd_soc_pcm_runtime`.
- Dependencies/integration/risk: sits between generic runtime handling and per-link callbacks, complementing card/component/dai helper layers. Study note: this is orchestration API only; the actual policy and rollback behavior are implemented elsewhere.

## `sources/bpf-next/include/sound/soc-topology.h`
- Purpose: firmware-topology loading/unloading interface for dynamically creating ASoC controls, widgets, routes, DAIs, and links.
- Important symbols/config: `enum snd_soc_dobj_type` classifies dynamic objects; `struct snd_soc_dobj` is the generic dynamic-object carrier; `snd_soc_tplg_kcontrol_ops`, `snd_soc_tplg_bytes_ext_ops`, `snd_soc_tplg_widget_events`, and `snd_soc_tplg_ops` define component-driver callback contracts; `snd_soc_tplg_get_data()` extracts payload after a topology header; load/remove APIs are gated by `CONFIG_SND_SOC_TOPOLOGY`.
- Dependencies/integration/risk: bridges vendor or firmware topology blobs into live ASoC runtime objects. Risk is unload symmetry and type correctness: every dynamically added object must be tagged and unwound consistently, or the component’s control/DAPM/link state will leak or desynchronize.

## `sources/bpf-next/include/sound/soc-usb.h`
- Purpose: ASoC-side representation of external USB audio devices and USB offload route mapping.
- Important symbols/config: `snd_soc_usb_device` records sound-card/chip indices and per-direction PCM index arrays; `snd_soc_usb` registers a component-backed USB port with connection callbacks and a route-info callback keyed by `enum snd_soc_usb_kctl`; all APIs are conditionally stubbed under `CONFIG_SND_SOC_USB`.
- Dependencies/integration/risk: integrates USB sound connection events with an ASoC backend/offload model, including jack setup and route reporting. Study note: “route” here means card/PCM offload mapping, not a DAPM route, and the comments explicitly say capture-path support is not yet tested.

## `sources/bpf-next/include/sound/soc.h`
- Purpose: umbrella ASoC header exposing the main public kernel API, core structures, control-construction macros, OF helpers, registration functions, and lock helpers.
- Important symbols/config: major runtime objects are `snd_soc_card`, `snd_soc_pcm_runtime`, `snd_soc_dai_link`, `snd_soc_dai_link_component`, `snd_soc_codec_conf`, `snd_soc_aux_dev`, `soc_mixer_control`, `soc_bytes`, and `soc_enum`; the header also defines a very large family of `SOC_*` and `SND_SOC_*` control-builder macros, card/component registration APIs, runtime math helpers, DAI-link definition macros, OF parsing helpers, and DAPM/DPCM mutex wrappers.
- Dependencies/integration/risk: this is the central integration surface joining cards, components, DAIs, DAPM, DPCM, topology, AC97, OF, controls, and PM. Study note: most machine and codec drivers anchor on four concepts from this file family: `snd_soc_card`, `snd_soc_dai_link`, `snd_soc_pcm_runtime`, and the kcontrol-building macros; risks come from its breadth, heavy macro use, and fields whose lifetimes are managed across multiple layers.
