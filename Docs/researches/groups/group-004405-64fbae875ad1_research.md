## `sources/bpf-next/sound/usb/line6/playback.c`
- **Purpose:** Core USB-iso playback path for Line 6 PCM devices. It prepares output URBs from the ALSA ring buffer, applies software volume/monitoring/impulse-test transforms, and feeds period notifications back to ALSA.
- **Important symbols:** `change_volume()` handles 16-bit stereo (`bytes_per_frame == 4`) and packed 24-bit stereo (`== 6`); `create_impulse_test_signal()` reuses `prev_fbuf` and injects an impulse byte periodically; `submit_audio_out_urb()` computes packet lengths from `rates.rats[0]` and `intervals_per_second`; `audio_out_callback()` rotates URBs and calls `snd_pcm_period_elapsed()`.
- **Dependencies:** ALSA PCM runtime (`snd_pcm_runtime`, `snd_pcm_ops`), USB URBs/iso packet descriptors, Line 6 capture helpers (`line6_capture_copy`, `line6_capture_check_period`), and Line 6 PCM/core state from `driver.h`, `pcm.h`, `capture.h`.
- **Integration role:** Exported `snd_line6_playback_ops` plugs into per-device PCM setup; `line6_create_audio_out_urbs()` allocates/fills constant URB fields, and `line6_submit_audio_out_all_urbs()` primes the playback queue.
- **Risks:** `submit_audio_out_urb()` logs `usb_submit_urb()` failure but still returns `0`, so callers cannot distinguish submit failure from success. The file explicitly warns `LINE6_ISO_PACKETS != 1` may break sizing logic. Software monitor mixing only supports 4-byte frames. The monitor-path condition mixes `test_bit()` with raw truthiness checks on `out.running` / `in.running`, which is a consistency hazard if those fields are bitmasks.
- **Study notes:** Trace `prev_fbuf` ownership across capture/playback; it is the handoff point for impulse generation and software monitoring. The packet-size algorithm is rate-rational rather than fixed-size, so `prev_fsize`, `out.count`, `frame_increment`, and `frame_factor` are the key timing variables.

## `sources/bpf-next/sound/usb/line6/playback.h`
- **Purpose:** Public playback-side declarations for the Line 6 PCM path.
- **Important symbols:** `USE_CLEAR_BUFFER_WORKAROUND` enables buffer clearing in the completion callback to suppress repeated monitor noise on some TonePort full-duplex setups; exports `snd_line6_playback_ops`, `line6_create_audio_out_urbs()`, and `line6_submit_audio_out_all_urbs()`.
- **Dependencies:** ALSA PCM types and `struct snd_line6_pcm` from `driver.h`.
- **Integration role:** Included by device drivers that initialize Line 6 PCM playback support.
- **Risks:** The workaround is explicitly acknowledged as a stopgap; it treats symptoms in the callback path rather than fixing the underlying monitor/buffer reuse issue.
- **Study notes:** This header is small, but the macro materially changes playback callback behavior via a compile-time switch.

## `sources/bpf-next/sound/usb/line6/pod.c`
- **Purpose:** Device-specific Line 6 POD/PODxt USB driver for control, PCM, sysfs reporting, and startup sequencing.
- **Important symbols/configuration:** `struct usb_line6_pod` extends `usb_line6` with monitor level, startup state, serial, firmware version, and device ID. `pod_pcm_properties` fixes the audio format at stereo `S24_3LE` with a rational rate of `78125/2` Hz. `pod_startup()` performs delayed version request, serial-number fetch, and eventual `snd_card_register()`.
- **Dependencies:** Line 6 core helpers (`line6_probe`, `line6_init_pcm`, sysex send/read helpers), ALSA controls/PCM, and USB device matching via `pod_id_table` / `pod_properties_table`.
- **Integration role:** `pod_probe()` passes the selected `line6_properties` entry and `pod_init()` into the shared Line 6 probe path. The driver adds sysfs attributes under `pod/` and an ALSA mixer control named `"Monitor Playback Volume"`.
- **Risks:** Message parsing relies on fixed byte offsets in `buffer_message` without local length checks. `pod_set_system_param_int()` ignores transmit failures after allocation succeeds. Startup/card registration is intentionally delayed to avoid a device-side “Invalid Code Error 07”, so control-message timing is part of device correctness.
- **Study notes:** The sysex parameter format is nibble-packed: a 16-bit integer is split across four 4-bit data bytes. The monitor control path is device-side/hardware-monitor oriented, unlike TonePort’s software-monitor control.

## `sources/bpf-next/sound/usb/line6/podhd.c`
- **Purpose:** Driver for POD HD and POD X3 family devices, covering PCM, optional control interface claiming, startup probing, sysfs metadata, and monitor-volume control.
- **Important symbols/configuration:** `podhd_pcm_properties` is 48 kHz stereo `S24_3LE`; `podx3_pcm_properties` exposes 8-channel capture. `podhd_dev_start()` sends vendor control requests plus several `line6_read_data()` calls and extracts a 24-bit firmware version. `podhd_set_monitor_level()` maps integer `0..100` to raw little-endian float payloads via `float_zero_to_one_lookup[]`.
- **Dependencies:** Line 6 core (`line6_probe`, `line6_init_pcm`, `line6_read_serial_number`, `line6_send_raw_message`), ALSA control/PCM, and USB control transfers/interface claiming.
- **Integration role:** `podhd_init()` conditionally claims a separate control interface, installs sysfs attrs under `podhd/`, sets up PCM, optionally installs `"Monitor Playback Volume"`, and either registers immediately or defers registration through `startup_work`.
- **Risks:** `podhd_init()` claims `ctrl_if` for devices with `LINE6_CAP_CONTROL`, but `podhd_disconnect()` only releases it for `LINE6_CAP_CONTROL_INFO`; that mismatch is a strong cleanup risk for devices that have control but no control-info capability. `podhd_startup()` ignores `podhd_dev_start()` failures and still proceeds to read serial/register the card. The protocol constants in startup and monitor messages are mostly undocumented magic values.
- **Study notes:** This file is a good contrast with `pod.c`: POD HD monitor control uses raw binary control payloads, not sysex nibble encoding, and some models expose richer PCM topology (`PODX3` capture channels).

## `sources/bpf-next/sound/usb/line6/toneport.c`
- **Purpose:** TonePort/GuitarPort/POD Studio driver with PCM setup, software monitor control, optional capture-source selection, and optional LED support.
- **Important symbols/configuration:** `toneport_pcm_properties` fixes stereo `S16_LE` at 44.1 kHz. `toneport_source_info[]` defines four source-select command codes. `toneport_setup()` syncs a device clock word at address `0x80c6`, sends enable/source commands, initializes LEDs, and schedules delayed PCM-monitor acquisition.
- **Dependencies:** Line 6 PCM/core helpers (`line6_init_pcm`, `line6_pcm_acquire`, `line6_pcm_release`, `line6_read_data`, `line6_read_serial_number`), ALSA controls, USB vendor control messages, and the LED class subsystem.
- **Integration role:** `toneport_init()` installs PCM, monitor and optional `"PCM Capture Source"` controls, reads serial/firmware, registers LEDs for supported devices, performs device setup, and then registers the ALSA card.
- **Risks:** Several command paths ignore transport errors after `toneport_send_cmd()` is called, including source changes and LED updates. `toneport_startup()` unconditionally attempts to acquire the monitor stream and drops the return value. LED registration/removal is careful but device support is hardcoded by `toneport_has_led()`.
- **Study notes:** Unlike POD/POD HD, monitor volume here is a software-monitoring control backed by `line6pcm->volume_monitor` and stream acquire/release, not a device-side gain parameter.

## `sources/bpf-next/sound/usb/line6/variax.c`
- **Purpose:** Variax Workbench USB driver for control/MIDI startup and device activation; no PCM handling is present here.
- **Important symbols/configuration:** `struct usb_line6_variax` adds a mutable activation buffer and a startup stage. `variax_init_version[]`, `variax_init_done[]`, and `variax_activate[]` are the protocol markers that drive delayed startup. `variax_activate_async()` flips byte `VARIAX_OFFSET_ACTIVATE` before sending a raw message.
- **Dependencies:** Line 6 core startup/message hooks, USB device matching, delayed work, and ALSA card registration.
- **Integration role:** `variax_init()` installs message and disconnect hooks, duplicates the activation message buffer, and kicks off the delayed startup loop; `variax_probe()` binds device IDs to the shared Line 6 probe logic.
- **Risks:** `variax_startup()` registers the card without checking the return value. Startup depends on repeated delayed version requests until the device answers; if the protocol changes or replies never arrive, the loop persists. Message parsing again assumes complete/valid buffer contents.
- **Study notes:** The startup state machine is purely message-driven. Compare it with `pod.c`: both defer `snd_card_register()`, but Variax requires an explicit activate command between version detection and final setup.

## `sources/bpf-next/sound/usb/media.c`
- **Purpose:** Adds Media Controller entity/link management around the USB-audio ALSA driver so PCM streams and mixers can participate in a shared media graph.
- **Important symbols:** `snd_media_stream_init()` creates a per-stream `media_ctl`, entity, interface devnode, and mixer-to-stream link; `snd_media_start_pipeline()` / `snd_media_stop_pipeline()` call the media device’s `enable_source`/`disable_source`; `snd_media_mixer_init()` creates `MEDIA_ENT_F_AUDIO_MIXER` entities for mixer interfaces.
- **Dependencies:** Media Controller core (`media_device_*`, `media_entity_*`, `media_create_*`), ALSA USB structs (`snd_usb_audio`, `snd_usb_substream`), and mixer/card definitions from local headers.
- **Integration role:** This is optional glue used by USB-audio card setup/teardown. It creates one media device per USB audio device, then adds mixer/control/PCM nodes into that graph.
- **Risks:** `media_entity_pads_init()` return values are not checked in stream or mixer setup. Stream init links to every entity whose function is `MEDIA_ENT_F_AUDIO_MIXER`, so multi-mixer devices may accumulate multiple enabled links. Cleanup removes devnodes/entities, but link lifetime relies on media-core cleanup semantics rather than explicit link teardown everywhere.
- **Study notes:** Playback streams use mixer pad `1`; capture streams use pad `2`. The control interface devnode is shared across mixers via `chip->ctl_intf_media_devnode`.

## `sources/bpf-next/sound/usb/media.h`
- **Purpose:** Public declarations and config gating for the USB-audio Media Controller integration.
- **Important symbols/configuration:** `struct media_ctl` describes a per-stream media entity plus interface link and pipeline; `struct media_mixer_ctl` describes a mixer entity with `MEDIA_MIXER_PAD_MAX` pads. Under `CONFIG_SND_USB_AUDIO_USE_MEDIA_CONTROLLER`, the full API is exposed; otherwise inline no-op stubs are compiled.
- **Dependencies:** Media core headers and ALSA core types when enabled; only forward API signatures when disabled.
- **Integration role:** Lets the main USB-audio code call media hooks unconditionally without scattered `#ifdef`s.
- **Risks:** With the config disabled, callers silently get no-op behavior, so feature expectations must be tied to Kconfig rather than runtime probing.
- **Study notes:** `MEDIA_MIXER_PAD_MAX` is derived from `SNDRV_PCM_STREAM_LAST + 2`, matching one sink plus one source pad per ALSA stream direction.

## `sources/bpf-next/sound/usb/midi.c`
- **Purpose:** Main ALSA USB MIDI 1.0 implementation. It discovers MIDI endpoints, manages rawmidi devices/substreams, schedules input/output URBs, and adapts many vendor-specific packet protocols.
- **Important symbols/configuration:** `struct snd_usb_midi` is the top-level instance. `usb_protocol_ops` abstracts protocol-specific packetization. `snd_usbmidi_in_endpoint_create()` / `snd_usbmidi_out_endpoint_create()` allocate coherent buffers and URBs. `__snd_usbmidi_create()` is the central constructor and quirk switch. The file defines many protocol handlers: standard, Midiman, broken M-Audio running-status, CH345 broken sysex, CME, Akai, Novation, raw, FTDI, Tascam 122L, and Emagic.
- **Dependencies:** ALSA rawmidi/sequencer/control APIs, USB core, USB MIDI/class descriptors, power/helper/usbaudio local infrastructure, and device-specific quirk data from `snd_usb_audio_quirk`.
- **Integration role:** Used by the generic USB-audio driver and some device-specific drivers (for example UA-101) to attach MIDI streaming support to a USB interface. It also manages suspend/resume/disconnect for MIDI URBs.
- **Risks:** Descriptor parsing and endpoint detection are highly quirk-driven; malformed or nonstandard descriptors often cause early failure or protocol-specific fallback. Alternate-setting switching for Roland devices modifies interface state dynamically and couples to a mixer control (`"MIDI Input Mode"`). Error recovery relies on a timer-based resubmit loop after transient USB faults, which is robust but stateful and easy to misread.
- **Study notes:** The core control flow is: detect endpoints -> create rawmidi device -> create endpoint/port objects -> start input on demand. For understanding behavior, focus on `usb_protocol_ops`, `snd_usbmidi_do_output()`, `snd_usbmidi_in_urb_complete()`, and the quirk switch in `__snd_usbmidi_create()`. The large `snd_usbmidi_port_info[]` table is naming/seq-metadata only, not transport logic.

## `sources/bpf-next/sound/usb/midi.h`
- **Purpose:** Public API and endpoint-description types for the USB MIDI 1.0 implementation.
- **Important symbols/configuration:** `MIDI_MAX_ENDPOINTS` is fixed at `2`. `struct snd_usb_midi_endpoint_info` carries endpoint numbers, interrupt intervals, cable bitmasks, and associated jack IDs. The comments document which `quirk->data` layout is expected for each MIDI quirk type.
- **Dependencies:** Consumed by generic USB-audio code and device-specific drivers that call `snd_usbmidi_create()` or `__snd_usbmidi_create()`.
- **Integration role:** Defines the contract between quirk tables / special drivers and the generic MIDI constructor.
- **Risks:** The fixed two-endpoint model is a hard design limit in this layer; more complex interfaces must be represented within that constraint or by higher-level quirks.
- **Study notes:** The header comments are important: they encode the meaning of `quirk->data` for each supported quirk family.

## `sources/bpf-next/sound/usb/midi2.c`
- **Purpose:** USB MIDI 2.0 / UMP transport support with automatic fallback to the MIDI 1.0 implementation when the interface, quirk, or module parameters do not allow MIDI 2.0 use.
- **Important symbols/configuration:** Module parameters `midi2_enable` and `midi2_ump_probe` gate feature activation and UMP 1.1 endpoint probing. `struct snd_usb_midi2_endpoint` tracks one USB EP plus URBs and runtime state. `struct snd_usb_midi2_ump` groups one or two USB EPs into a UMP endpoint. `snd_usb_midi_v2_create()` is the entry point; it switches to altsetting 1, parses MIDI 2.0 endpoints and group terminal blocks (GTBs), starts input URBs, optionally probes UMP endpoint info, creates GTB-based blocks, then optionally attaches legacy rawmidi shims.
- **Dependencies:** ALSA UMP core (`snd_ump_*`), USB MIDI 2.0 descriptors (`midi-v2.h`), USB-audio core structures, and fallback `__snd_usbmidi_create()` from the MIDI 1.0 layer.
- **Integration role:** This is the preferred MIDI path when `CONFIG_SND_USB_AUDIO_MIDI_V2` is enabled and the interface exposes a MIDI 2.0 alternate setting; otherwise it delegates back to the MIDI 1.0 constructor.
- **Risks:** The implementation assumes altsetting `1` is the MIDI 2.0 view. GTB parsing is descriptor-driven and tolerant of partial information, so block/protocol info may fall back to static defaults. Input URBs are started globally for the interface, while output URBs are allocated per-open; that split is intentional but makes lifecycle analysis less linear than MIDI 1.0.
- **Study notes:** Read it in layers: endpoint parsing (`parse_midi_2_0_endpoints()`), EP pairing to UMPs (`find_matching_ep_partner()` / `create_midi2_ump()`), GTB parsing (`parse_group_terminal_blocks()`), then runtime URB handling (`submit_io_urbs()`, input/output completions). The code translates USB packet endianness with `cpu_to_le32_array()` / `le32_to_cpu_array()` around UMP payloads.

## `sources/bpf-next/sound/usb/midi2.h`
- **Purpose:** Public API for MIDI 2.0 support, with compile-time fallback stubs.
- **Important symbols/configuration:** When `CONFIG_SND_USB_AUDIO_MIDI_V2` is enabled, it exports create/suspend/resume/disconnect/free helpers; otherwise `snd_usb_midi_v2_create()` falls back directly to `__snd_usbmidi_create()` and the lifecycle helpers become empty inlines.
- **Dependencies:** `midi.h` for the MIDI 1.0 fallback constructor and shared types.
- **Integration role:** Lets callers prefer the MIDI 2.0 path uniformly and defer the actual choice to build config and runtime probing.
- **Risks:** Feature availability is split across Kconfig, module params in `midi2.c`, and interface-descriptor probing; callers only see a single API.
- **Study notes:** The header encodes the policy that MIDI 2.0 support is optional and non-breaking for existing MIDI 1.0 callers.

## `sources/bpf-next/sound/usb/misc/Makefile`
- **Purpose:** Build rule for the standalone `snd-ua101` USB driver.
- **Important symbols/configuration:** `snd-ua101-y := ua101.o` defines the object list; `obj-$(CONFIG_SND_USB_UA101) += snd-ua101.o` ties inclusion to Kconfig.
- **Dependencies:** Kernel kbuild and `CONFIG_SND_USB_UA101`.
- **Integration role:** Places `ua101.c` outside the generic `usbaudio` object set as its own module/driver.
- **Risks:** None visible here beyond the usual Kconfig-driven presence/absence.
- **Study notes:** This file confirms `ua101.c` is not just a helper; it is built as a dedicated USB sound driver.

## `sources/bpf-next/sound/usb/misc/ua101.c`
- **Purpose:** Dedicated driver for Edirol UA-101/UA-1000. It manages device-specific isochronous playback/capture synchronization, ALSA PCM setup, and MIDI attachment via the generic USB-MIDI layer.
- **Important symbols/configuration:** `queue_length` is a module parameter clamped between `MIN_QUEUE_LENGTH` and `MAX_QUEUE_LENGTH`; `struct ua101` holds stream state, capture-driven playback-rate feedback FIFO, workqueue state, and claimed interfaces. `detect_usb_format()` validates the audio format descriptors and endpoints. `start_usb_capture()` and `start_usb_playback()` manage altsetting 1 activation and URB submission. Playback submission is driven by capture packet sizes via `rate_feedback[]`.
- **Dependencies:** USB audio descriptors, ALSA PCM, the generic USB MIDI layer (`snd_usbmidi_create()` with a fixed-endpoint quirk), kernel workqueues/waitqueues, and multi-interface USB driver claiming.
- **Integration role:** Full standalone ALSA card driver for these devices. It claims multiple interfaces, sets up one playback and one capture PCM stream, and adds a single-cable MIDI interface.
- **Risks:** Playback depends on capture running first; failures in capture startup or feedback FIFO fill prevent playback. The code assumes one iso packet per URB and specific alternate-setting layouts (`altsetting 0` idle, `1` active). Suspend/resume hooks are stubbed out with `#if 0`, so power-management behavior is intentionally incomplete in this file.
- **Study notes:** The distinctive part is the synchronization model: playback packet sizes are not computed independently, they are copied from recently completed capture packets. For behavior tracing, start with `capture_urb_complete()`, `playback_work()`, and the open/prepare/start sequence for both PCM directions.
