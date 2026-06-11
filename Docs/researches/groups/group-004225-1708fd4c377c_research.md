## `sources/bpf-next/sound/hda/common/codec.c`
Core HDA codec implementation file. It owns codec lifecycle, verb transport retry logic, widget/pin cache population, mixer/control helpers, PCM registration, SPDIF helpers, stream setup/cleanup, jack polling, and runtime/system PM entry points.

Important symbols and state:
- `codec_exec_verb()` / `call_exec_verb()` wrap bus verb I/O with `cmd_mutex`, PM guards, retry-on-`-EAGAIN`, and optional bus reset fallback via `bus->response_reset`.
- Connection caching is centered on `struct hda_conn_list`, `snd_hda_get_conn_list()`, `snd_hda_override_conn_list()`, and `snd_hda_get_conn_index()`.
- Pin config state is layered: `user_pins` under `CONFIG_SND_HDA_RECONFIG`, then `driver_pins`, then `init_pins`; `snd_hda_codec_get_pincfg()` resolves in that order.
- Stream programming is cached in `struct hda_cvt_setup`; `snd_hda_codec_setup_stream()` and `__snd_hda_codec_cleanup_stream()` avoid redundant converter verbs and track cross-codec stream-tag conflicts with `dirty`.
- SPDIF control state lives in `codec->spdif_out` plus helpers like `convert_from_spdif_status()`, `snd_hda_create_dig_out_ctls()`, `snd_hda_spdif_ctls_assign()`, and shared-analog/SPDIF logic in `snd_hda_multi_out_*`.
- PM path is consolidated in `hda_set_power_state()`, `hda_call_codec_suspend()`, `hda_call_codec_resume()`, and `hda_codec_driver_pm`.

Dependencies and integration:
- Heavily depends on generic HD-audio core/regmap APIs (`snd_hdac_*`, `snd_hda_*`) plus ALSA control/PCM/jack infrastructure.
- Uses local helpers from `hda_local.h`, jack helpers from `hda_jack.h`, beep hooks from `hda_beep.h`, and hwdep/sysfs helpers.
- Serves as the glue layer between per-codec drivers (`hda_codec_driver->ops`) and the controller/bus layer in `controller.c`.

Risks and notable behaviors:
- Many caches are mutable and sometimes only lightly synchronized; comments explicitly warn `snd_hda_get_conn_list()` callers about concurrent override hazards.
- `snd_hda_codec_device_init()` uses `vsprintf()` into a fixed 31-byte buffer; safety depends on callers providing bounded format output.
- Power state transitions intentionally sleep on D3 entry and may retry up to 10 times; codec-specific filters can leave widgets at non-D0 states even after global resume.
- Stream cleanup defers actual hardware reset unless `do_now` or `no_sticky_stream`; stale `dirty` handling matters for stream-tag reuse.
- SPDIF state is split between cached control words and live widget assignment; reassignment/unassignment bugs would be easy to introduce.

Study notes:
- Read this file as the canonical map of `struct hda_codec` state machines: cache fill on probe, driver callbacks during build/init, runtime PM, and teardown.
- The mixer helper callbacks here explain most `HDA_CODEC_*` macros declared in `hda_local.h`.
- The DP MST helpers (`snd_hda_get_num_devices()`, `snd_hda_set_dev_select()`) are narrow but important for HDMI/DP pin behavior.

## `sources/bpf-next/sound/hda/common/controller.c`
Implements the common Intel HDA controller side: PCM ops bound to ALSA substreams, command/response transport, IRQ handling, codec probing, stream object allocation, and optional DSP-loader support.

Important symbols and flow:
- PCM open/prepare/trigger/close live in `azx_pcm_open()`, `azx_pcm_prepare()`, `azx_pcm_trigger()`, `azx_pcm_close()`. They bridge ALSA runtime state to `snd_hdac_stream_*` and codec `hinfo->ops`.
- `azx_pcm_hw_params()` builds BDLE periods; `azx_pcm_hw_free()` tears stream state down and calls `snd_hda_codec_cleanup()`.
- Transport fallback ladder is in `azx_rirb_get_response()`: normal RIRB, polling mode, MSI disable, bus reset retry, then `single_cmd` mode.
- Single-command PIO path is implemented by `azx_single_send_cmd()` / `azx_single_get_response()` and selected by `chip->single_cmd` or `bus->use_pio_for_commands`.
- Probe and setup logic is spread across `azx_bus_init()`, `azx_probe_codecs()`, `azx_codec_configure()`, `azx_init_streams()`, and `snd_hda_attach_pcm_stream()`.
- `azx_interrupt()` handles both stream IRQs and RIRB response servicing, carefully clearing RIRB interrupt status before buffer update to avoid polling fallback races.

Dependencies and integration:
- Uses controller definitions from `hda_controller.h`, local codec-side APIs from `hda_local.h`, and tracepoints from `controller_trace.h`.
- Calls into codec core via `snd_hda_codec_new()`, `snd_hda_codec_prepare()`, `snd_hda_power_up/down()`, and stream delay hooks.
- Builds on generic `hdac_bus`/`hdac_stream` APIs for ring buffers, command transport, DMA, and time counters.

Risks and notable behaviors:
- Trigger uses grouped stream sync bits and modifies hardware under `reg_lock`; ordering matters for start/stop synchronization.
- Probe failures reset the whole chip because accesses to nonexistent codecs can poison later communication.
- `azx_get_sync_time()` is x86-only and retries around wall-clock rollover; timestamp consumers must handle `-EIO`/`-ENXIO`.
- `snd_hda_attach_pcm_stream()` silently continues on some attach failures higher up; device discovery may degrade rather than fail hard.
- Runtime timestamp capabilities are selectively disabled for capture due to unresolved digital-input handling.

Study notes:
- This is the controller-side counterpart to `codec.c`: controller owns DMA, stream tags, probe, interrupts; codec owns widget semantics.
- The fallback path in `azx_rirb_get_response()` is central to resilience and explains why codec verb execution retries on `-EAGAIN`.
- DSP loader code under `CONFIG_SND_HDA_DSP_LOADER` temporarily commandeers a playback stream and restores saved state.

## `sources/bpf-next/sound/hda/common/controller_trace.h`
Tracepoint definition header for controller PCM operations and position reporting.

Important symbols:
- `TRACE_EVENT(azx_pcm_trigger)` records ALSA card number, stream index, and trigger command.
- `TRACE_EVENT(azx_get_position)` records card, stream index, byte position, and computed delay.
- `DECLARE_EVENT_CLASS(azx_pcm)` plus `DEFINE_EVENT()` instances cover `azx_pcm_open`, `azx_pcm_close`, `azx_pcm_hw_params`, and `azx_pcm_prepare`, all keyed by `stream_tag`.

Dependencies and integration:
- Included with `CREATE_TRACE_POINTS` from `controller.c`.
- Depends on `struct azx` and `struct azx_dev` shape from `hda_controller.h`.

Risks and study notes:
- Trace payload is intentionally small; it is useful for sequencing and tag/index correlation, not full hardware state.
- `TRACE_INCLUDE_PATH .` means include path assumptions matter if this file is moved.

## `sources/bpf-next/sound/hda/common/hda_auto_parser.h`
Header for BIOS/default-pin auto-configuration parsing helpers.

Important symbols:
- Defines input/output pin categories (`AUTO_PIN_MIC`, `AUTO_PIN_LINE_OUT`, etc.), output/input count limits, and `struct auto_pin_cfg_item`.
- `struct auto_pin_cfg` collects discovered analog/digital outputs, inputs, mono out, and digital type metadata.
- `snd_hda_parse_pin_defcfg()` is the main parser entry point; behavior flags include `HDA_PINCFG_NO_HP_FIXUP`, `HDA_PINCFG_NO_LO_FIXUP`, `HDA_PINCFG_HEADSET_MIC`, and `HDA_PINCFG_HEADPHONE_MIC`.
- Inline accessors like `auto_cfg_hp_outs()` and `auto_cfg_speaker_pins()` normalize cases where the primary line-out type doubles as HP/speaker out.

Dependencies and integration:
- Depends on `hda_local.h` types and macros.
- Consumed by jack/control/parser code, visible here via label helpers and `struct auto_pin_cfg` references in `jack.c`.

Risks and study notes:
- This file is API-only in the provided subset; parser implementation is elsewhere, so semantics should be inferred only from declared fields/flags.
- Fixed array sizes (`AUTO_CFG_MAX_INS`, `AUTO_CFG_MAX_OUTS`) are parser contract limits worth checking in implementation.

## `sources/bpf-next/sound/hda/common/hda_beep.h`
Header for optional HD-audio digital beep device support.

Important symbols:
- `struct hda_beep` stores input-device handle, codec, target NID, tone state, enable/playback flags, work item, and an optional `power_hook`.
- Mode constants are `HDA_BEEP_MODE_OFF` and `HDA_BEEP_MODE_ON`.
- Public APIs under `CONFIG_SND_HDA_INPUT_BEEP`: `snd_hda_enable_beep_device()`, `snd_hda_attach_beep_device()`, `snd_hda_detach_beep_device()`; otherwise attach/detach stub out.

Dependencies and integration:
- Tied to `struct hda_codec`.
- `codec.c` invokes `snd_hda_detach_beep_device()` during cleanup.

Risks and study notes:
- Only interface is visible here; actual tone generation, workqueue behavior, and mixer integration are outside this subset.
- `keep_power_at_enable` and `power_hook` imply beep can affect PM semantics.

## `sources/bpf-next/sound/hda/common/hda_controller.h`
Primary shared controller header describing HDA controller capabilities, stream wrappers, controller callbacks, and exported controller-side APIs.

Important symbols:
- Driver capability bitfield `AZX_DCAPS_*` controls transport, PM, MSI, stream-tag, buffer, and reset quirks.
- `struct azx_dev` wraps `struct hdac_stream` with IRQ/position flags.
- `struct hda_controller_ops` abstracts controller-specific hooks such as MSI reset, position validation, and link power control.
- `struct azx_pcm` binds ALSA `snd_pcm` instances back to controller, codec, and logical HDA PCM.
- `struct azx` is the controller object: embedded `struct hda_bus`, stream counts/indexes, callbacks, mutexes, PCM list, probe mask, feature flags, and optional saved DSP-loader stream state.

Dependencies and integration:
- Pulls in ALSA PCM/core headers and HDA codec/register definitions.
- Used pervasively by `controller.c`; codec code interacts indirectly through embedded `struct hda_bus`.

Risks and study notes:
- Capability bits are the main “configuration ABI” for controller behavior in this subset.
- `azx_bus(chip)` and `bus_to_azx()` are central conversion macros; many controller functions depend on embedded layout stability.

## `sources/bpf-next/sound/hda/common/hda_jack.h`
Public jack-detection interface and data structures for HDA codecs.

Important symbols:
- `struct hda_jack_tbl` is the persistent jack record: pin/device IDs, unsolicited tag, callbacks, cached `pin_sense`, gating relationships, type, button state, and `snd_jack *`.
- `struct hda_jack_callback` carries per-callback function pointer, unsolicited result, and arbitrary `private_data`.
- Detection/report helpers include `snd_hda_jack_detect_enable[_callback]_mst()`, `snd_hda_jack_pin_sense()`, `snd_hda_jack_detect_state_mst()`, `snd_hda_jack_add_kctl_mst()`, `snd_hda_jack_report_sync()`, `snd_hda_jack_unsol_event()`, and `snd_hda_jack_poll_all()`.
- Inline wrappers provide non-MST forms for the common `dev_id == 0` case.

Dependencies and integration:
- Depends on ALSA jack infrastructure and `struct auto_pin_cfg`.
- Implemented by `jack.c`; used from codec PM/resume and jack-building flows.

Risks and study notes:
- DP MST support is explicit in the API shape; many helpers take `dev_id`.
- `block_report`, `gating_jack`, and button routing indicate jack reporting is more stateful than simple presence detection.

## `sources/bpf-next/sound/hda/common/hda_local.h`
Large internal helper header for common codec-side code. It defines control-construction macros, PCM/SPDIF/mux/fixup data structures, power helpers, widget/pin helpers, and many internal function prototypes.

Important symbols and configuration:
- Mixer/control macro family `HDA_CODEC_VOLUME*`, `HDA_CODEC_MUTE*`, `HDA_COMPOSE_AMP_VAL*` encodes NID/channel/index/direction into `private_value`.
- `struct hda_multi_out` models analog and digital output topology, SPDIF sharing, follower digital outputs, and cached PCM capability intersections.
- Fixup framework types include `struct hda_fixup`, `struct hda_quirk`, `struct snd_hda_pin_quirk`, and action/type enums such as `HDA_FIXUP_ACT_INIT`.
- Pin and widget helpers: `get_wcaps()`, `get_wcaps_type()`, `snd_hda_query_pin_caps()`, `snd_hda_set_pin_ctl[_cache]()`, `snd_hda_correct_pin_ctl()`, `snd_hda_codec_[get|set]_pin_target()`.
- Power/loopback helpers include `struct hda_amp_list`, `struct hda_loopback_check`, `snd_hda_check_amp_list_power()`, and `snd_hda_codec_eapd_power_filter()`.

Dependencies and integration:
- This is the common internal interface used by nearly every file in the subset.
- It binds generic ALSA/HDA APIs to common-code conventions and exposes prototypes implemented across `codec.c`, `jack.c`, `proc.c`, and optional feature files.

Risks and study notes:
- Many helpers encode semantics into bit-packed integers and macros; tracing a control often starts with decoding `private_value` using the `get_amp_*` macros here.
- Because this is an internal umbrella header, behavior is scattered; it is best read alongside the implementation files that realize each prototype cluster.

## `sources/bpf-next/sound/hda/common/hwdep.c`
Implements the codec hwdep character-device interface for raw user-space access to verbs and widget capability cache.

Important symbols:
- `verb_write_ioctl()` executes a raw verb assembled from user input and returns the result.
- `get_wcap_ioctl()` exposes cached widget caps, with explicit bounds checking and `array_index_nospec()` to avoid speculative out-of-bounds access.
- `hda_hwdep_ioctl()` handles `HDA_IOCTL_PVERSION`, `HDA_IOCTL_VERB_WRITE`, and `HDA_IOCTL_GET_WCAP`.
- `hda_hwdep_open()` requires `CAP_SYS_RAWIO`.
- `snd_hda_create_hwdep()` registers `SNDRV_HWDEP_IFACE_HDA`, installs ioctl handlers, and attaches sysfs groups from `snd_hda_dev_attr_groups`.

Dependencies and integration:
- Depends on codec core, hwdep ABI declarations from `<sound/hda_hwdep.h>`, and `hda_local.h`.
- `codec.c` calls `snd_hda_create_hwdep()` during codec device setup.

Risks and study notes:
- Raw verb access is intentionally privileged; mistakes here can directly perturb codec state.
- Only widget caps come from cache; raw verbs can read live hardware state and bypass higher-level synchronization expectations.

## `sources/bpf-next/sound/hda/common/jack.c`
Implements HDA jack table management, presence sensing, unsolicited-event handling, polling fallback, jack kcontrol creation, gating logic, and button/key routing.

Important symbols and flow:
- `is_jack_detectable()` checks codec-wide disable flags, pin caps, default-config `NO_PRESENCE`, and unsol/polling availability.
- `snd_hda_jack_tbl_new()` creates per-pin/per-device entries while reusing tags across DP MST device entries on the same NID.
- `jack_detect_update()` refreshes cached sense, applies phantom/gating behavior, and cascades dirtiness to gated jacks.
- `snd_hda_jack_detect_enable_callback_mst()` enables unsolicited responses unless polling is configured.
- `snd_hda_jack_add_kctls()` auto-creates ALSA jack objects from `auto_pin_cfg`; naming special-cases headphone mics.
- `snd_hda_jack_unsol_event()` and `snd_hda_jack_poll_all()` are the two event ingestion paths; both feed callbacks then `snd_hda_jack_report_sync()`.

Dependencies and integration:
- Uses parser metadata from `hda_auto_parser.h`, public structures from `hda_jack.h`, and codec helpers from `hda_local.h`.
- Codec PM/resume code marks all jacks dirty and triggers sync/polling from `codec.c`.

Risks and notable behaviors:
- Gating relationships make report order important; `snd_hda_jack_report_sync()` intentionally updates all cached states before reporting.
- DP MST handling shares tags across same-NID device entries to avoid duplicate unsolicited setup.
- Button routing can redirect from a key-generating pin to another jack record; debugging requires checking `key_report_jack`, not just `button_state`.

Study notes:
- This file is the authoritative implementation for the abstractions declared in `hda_jack.h`.
- The jack table is both cache and event-routing graph; it is more than a simple list of pins.

## `sources/bpf-next/sound/hda/common/proc.c`
Implements the read-only procfs diagnostic dump for each codec, exposing topology, caps, power state, GPIO, pin config, connection lists, PCM caps, processing coefficients, and more.

Important symbols and output helpers:
- `print_codec_info()` is the top-level dump generator; it powers up the codec, prints core identity, walks AFG child nodes, and emits per-widget diagnostics.
- Helpers decode most key HDA concepts: `print_amp_caps()`, `print_amp_vals()`, `print_pin_caps()`, `print_pin_ctls()`, `print_audio_io()`, `print_digital_conv()`, `print_power_state()`, `print_conn_list()`, and `print_gpio()`.
- DP MST-specific inspection is handled by `print_device_list()` and `print_dpmst_connections()`.
- Processing-coefficient dumping is controlled by module parameter `dump_coef`; `can_dump_coef()` also consults `codec->dump_coef`.
- `snd_hda_codec_proc_new()` registers `codec#<addr>` proc entries.

Dependencies and integration:
- Uses many low-level verb reads directly plus helper APIs from `hda_local.h`.
- Consumes codec-side caches like `codec->mixers`, `codec->nids`, `codec->pcm_list_head`, and connection cache comparisons via `snd_hda_get_conn_list()`.

Risks and study notes:
- Coefficient dumping is explicitly racy because it temporarily changes the codec coefficient index without external serialization.
- This is diagnostic code, but it exercises live hardware heavily; output meaning often mirrors the same helper logic used elsewhere in the subsystem.
- Good file for studying how HDA capabilities, pin defaults, and widget relations are interpreted in practice.
