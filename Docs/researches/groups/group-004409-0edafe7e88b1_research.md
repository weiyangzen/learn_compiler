## `sources/bpf-next/sound/usb/mixer_us16x08.c`
- Purpose: vendor-specific ALSA mixer implementation for the Tascam US-16x08, exposing routing, channel/master controls, EQ, compressor, and meter data through ALSA kcontrols.
- Key pieces: hard-coded USB control-message templates (`route_msg`, `mix_msg_*`, `comp_msg`, `eqs_msq`); `snd_us16x08_*_{get,put,info}` handlers; cache-backed state in `usb_mixer_elem_info`; private stores for compressor/EQ/meter state; `snd_us16x08_controls_create()` builds all controls when `bInterfaceNumber == 3`.
- Dependencies/integration: sits on top of ALSA USB mixer core (`snd_usb_ctl_msg`, `snd_usb_mixer_add_control`, `snd_ctl_new1`) and the local header’s ID/bias macros. The device protocol is entirely encoded as byte arrays plus index/bias rewriting before each control transfer.
- Risks/study notes: protocol is opaque and magic-number-heavy, so header constants and packet byte positions matter. Several setters treat only `err > 0` as success and some (`snd_us16x08_comp_put`, `snd_us16x08_eqswitch_put`, `snd_us16x08_eq_put`, `snd_us16x08_meter_put`) unconditionally return `1`, so ALSA may report “changed” even after failed device writes. EQ/compressor state is cached locally and can diverge from hardware if transfers fail.

## `sources/bpf-next/sound/usb/mixer_us16x08.h`
- Purpose: local protocol/config header for the US-16x08 mixer driver.
- Key pieces: bias packing macros for `kcontrol->private_value` (`SND_US16X08_KC*`), vendor request/type constants, meter-field extraction macros (`MUA*`/`MUB*`/`MUC*`), control IDs for channel/EQ/compressor/routing, and the EQ/compressor/meter store structs.
- Dependencies/integration: shared by `mixer_us16x08.c`; IDs are designed so bit slicing (`EQ_STORE_BAND_IDX`, `EQ_STORE_PARAM_IDX`, `COMP_STORE_IDX`) recovers band/parameter/store indices directly from control IDs.
- Risks/study notes: the ID encoding scheme is part of the implementation contract. Any ID changes must preserve the bit layout used by the macros or the store indexing logic breaks.

## `sources/bpf-next/sound/usb/pcm.c`
- Purpose: core USB-audio PCM runtime implementation: format selection, sync-endpoint setup, hw constraints, PM/state transitions, and URB preparation/retirement for playback and capture.
- Key pieces: format search (`find_format`, exported wrappers), sync/pitch setup (`snd_usb_audioformat_set_sync_ep`, `snd_usb_init_pitch`), hw-param/open/close/prepare/free paths, dynamic ALSA hw rules (`hw_rule_*`, `setup_hw_info`), URB data movement (`retire_capture_urb`, `prepare_playback_urb`, DSD/DOP helpers), and trigger callbacks wired into `snd_usb_playback_ops` / `snd_usb_capture_ops`.
- Dependencies/integration: central coordinator between ALSA PCM, USB endpoint management (`endpoint.h`), UAC clocks, power domains (`power.h`), media graph helpers, and implicit-feedback handling. `snd_usb_set_pcm_ops()` is the public entry point for attaching these ops to a PCM device.
- Risks/study notes: this file is concurrency-sensitive and lock-heavy (`chip->mutex`, substream spinlock, PM locks, endpoint callbacks). Format selection is not just “first match”: it prefers compatible sync types and larger packet sizes. Low-latency playback, implicit feedback, and DSD handling are the most stateful paths to study first.

## `sources/bpf-next/sound/usb/pcm.h`
- Purpose: public interface for the USB-audio PCM layer.
- Key pieces: declarations for PCM ops setup, suspend/resume, fixed-rate detection, pitch init, buffer preallocation, sync-EP discovery, format lookup, and hw_params/hw_free helpers.
- Dependencies/integration: used by other USB-audio units, including the Qualcomm offload code, to drive standard stream setup without duplicating internals from `pcm.c`.
- Risks/study notes: the header shows which PCM helpers are intended as cross-file APIs; `snd_usb_hw_params()` / `snd_usb_hw_free()` are especially important because external code uses them outside normal ALSA userspace-triggered flows.

## `sources/bpf-next/sound/usb/power.c`
- Purpose: UAC3 power-domain discovery and state-switch logic.
- Key pieces: `snd_usb_find_power_domain()` scans class-specific interface descriptors for `UAC3_POWER_DOMAIN` records and matches entity IDs; `snd_usb_power_domain_set()` reads current state, writes a new one, and waits recovery times for D1/D2 to D0 transitions.
- Dependencies/integration: called by PCM suspend/resume and stream state transitions in `pcm.c`; relies on UAC2/UAC3 control requests over the device control pipe plus helper routines for descriptor validation and interface-number extraction.
- Risks/study notes: recovery delays are derived from descriptor fields and multiplied by 50 microseconds. Transition-to-D0 handling only expects prior states D1 or D2; anything else becomes `-EINVAL`.

## `sources/bpf-next/sound/usb/power.h`
- Purpose: declarations and shared types for UAC3 power-domain support.
- Key pieces: `struct snd_usb_power_domain`, power-state enum (`D0/D1/D2`), lookup/set APIs, and autoresume/autosuspend declarations.
- Dependencies/integration: consumed by PCM/power-management paths; `ctrl_iface` is retained so later state-change requests know which control interface to target.
- Risks/study notes: the struct stores recovery timings as integers from descriptors, so callers assume descriptor parsing already validated the underlying UAC3 data.

## `sources/bpf-next/sound/usb/proc.c`
- Purpose: procfs/debug-info support for USB-audio devices and streams.
- Key pieces: simple card-level proc entries (`usbbus`, `usbid`), stream-format dumping (`proc_dump_substream_formats`), endpoint runtime status dumping, and per-PCM proc node creation via `snd_usb_proc_pcm_format_add()`.
- Dependencies/integration: reads from `snd_usb_audio`, `snd_usb_stream`, `snd_usb_substream`, `audioformat`, and endpoint state; used for observability rather than control.
- Risks/study notes: output mixes static capability data with live runtime state. Only some paths take `chip->mutex`, so the proc output is best read as diagnostic snapshot text, not a strict transactional view.

## `sources/bpf-next/sound/usb/proc.h`
- Purpose: proc/debug API declarations for the USB-audio core.
- Key pieces: `snd_usb_audio_create_proc()` and `snd_usb_proc_pcm_format_add()`.
- Dependencies/integration: thin header used by code that creates the card-level and PCM-level proc entries.
- Risks/study notes: no policy here; the interesting behavior is entirely in `proc.c`.

## `sources/bpf-next/sound/usb/qcom/Makefile`
- Purpose: build glue for Qualcomm USB-audio offload support.
- Key pieces: aggregates `usb_audio_qmi_v01.o`, `qc_audio_offload.o`, and `mixer_usb_offload.o` into `snd-usb-audio-qmi.o`; gated by `CONFIG_SND_USB_AUDIO_QMI`.
- Dependencies/integration: this is a separate optional subcomponent layered onto the generic USB-audio driver.
- Risks/study notes: the feature boundary is clear at Kconfig/build level; if offload code is missing at runtime, this Makefile is the build-time reason.

## `sources/bpf-next/sound/usb/qcom/mixer_usb_offload.c`
- Purpose: adds read-only ALSA controls that expose USB offload routing chosen by the SoC USB backend.
- Key pieces: card/PCM index packing macros (`PCM_IDX`, `CARD_IDX`), getter/info pairs for “mapped card” and “mapped PCM”, and `snd_usb_offload_create_ctl()` which creates per-playback-PCM controls.
- Dependencies/integration: bridges USB-audio card state to `snd_soc_usb_update_offload_route()` from the ASoC USB backend. Controls are attached during Qualcomm offload probe.
- Risks/study notes: global `snd_kcontrol_new` templates are mutated in place before each `snd_ctl_new1()` call; that is fine in the current sequential creation path but is not reentrant-friendly. Getters suppress backend errors by returning 0 after stuffing `-1` sentinel values.

## `sources/bpf-next/sound/usb/qcom/mixer_usb_offload.h`
- Purpose: declaration header for creating Qualcomm offload mixer controls.
- Key pieces: `snd_usb_offload_create_ctl(struct snd_usb_audio *chip, struct device *bedev)`.
- Dependencies/integration: used by `qc_audio_offload.c` after the offload backend and USB card are connected.
- Risks/study notes: minimal surface area; the interesting contract is that the backend device must be a valid SoC USB offload device.

## `sources/bpf-next/sound/usb/qcom/qc_audio_offload.c`
- Purpose: Qualcomm-specific USB audio offload bridge that hands USB stream resources to an external DSP via QMI and xHCI sideband interfaces.
- Key pieces: global device/service state (`uadev[]`, `uaudio_qdev`, `uaudio_svc`), IOVA management (`uaudio_get_iova` / `uaudio_put_iova`, map/unmap helpers), QMI request handling (`handle_uaudio_stream_req`), stream bring-up/teardown (`enable_audio_stream`, `disable_audio_stream`, `prepare_qmi_response`), xHCI sideband event handling, and auxiliary-driver probe/remove hooks that register `snd_usb_platform_ops`.
- Dependencies/integration: pulls together ALSA USB core (`snd_usb_hw_params/free`, platform connect/disconnect hooks), ASoC USB backend (`snd_soc_usb_*`), Qualcomm QMI, xHCI sideband resource export, IOMMU mapping, and the QMI wire schema from `usb_audio_qmi_v01.h`.
- Risks/study notes: this is global-state-heavy and cleanup-sensitive. Visible issues include an ignored return from `qc_usb_audio_offload_init_qmi_dev()`, `qc_usb_audio_offload_fill_avail_pcms()` always returning `-1`, and `enable_audio_stream()` accepting `datainterval` without using it in the shown code, so QMI `service_interval` appears parsed but not applied here. Also study type/error paths closely: resource mapping, kref-based lifetime, and disconnect/suspend coordination are the failure-prone parts.

## `sources/bpf-next/sound/usb/qcom/usb_audio_qmi_v01.c`
- Purpose: QMI schema/serialization tables for the Qualcomm USB-audio offload protocol.
- Key pieces: `qmi_elem_info` arrays for `mem_info_v01`, endpoint/interface descriptors, stream request/response/indication messages, and nested app-memory structures.
- Dependencies/integration: consumed by QMI send/receive paths in `qc_audio_offload.c`; this file is effectively the ABI encoder/decoder description for the wire format.
- Risks/study notes: there is almost no control flow here, but the ABI is brittle. Field order, offsets, TLV IDs, and max-message sizes must stay aligned with both the header structs and the remote DSP implementation.

## `sources/bpf-next/sound/usb/qcom/usb_audio_qmi_v01.h`
- Purpose: protocol header for the Qualcomm USB-audio QMI service.
- Key pieces: service/message IDs, wire structs for memory and USB descriptors, enums for stream status/device indication/speed, request/response/indication payload structs, and declared max message lengths plus exported `qmi_elem_info` tables.
- Dependencies/integration: shared contract between QMI marshalling code and the offload control logic. The response struct includes xHCI memory handoff info, USB descriptors, and controller/interrupter metadata needed by the DSP.
- Risks/study notes: this is ABI surface, not internal-only structure. Changes to enum values, struct layout, or message-length constants are externally visible and must stay synchronized with the corresponding `.c` element-info tables and remote client expectations.
