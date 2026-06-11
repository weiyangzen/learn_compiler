## `sources/bpf-next/sound/usb/card.h`
- Purpose: core shared model for USB-audio streaming state across ALSA USB audio code: format descriptions, URB context, endpoint state, substreams, streams, and platform callback hooks.
- Important symbols/configuration: `MAX_NR_RATES`, `MAX_PACKS`, `MAX_PACKS_HS`, `MAX_URBS`, `SYNC_URBS`, `MAX_QUEUE`; `struct audioformat` carries protocol/format/rate/clock/implicit-feedback metadata; `struct snd_usb_endpoint` stores URB rings, packet sizing, sync/frequency tracking, and hw-constraint state; `struct snd_usb_substream` binds ALSA PCM state to data/sync endpoints.
- Dependencies/integration: depends on Linux USB, ALSA PCM/control types, and other local modules (`clock`, `endpoint`, `pcm`) via forward declarations; this header is the central ABI between format parsing, clock management, endpoint transport, and PCM logic.
- Risks/study notes: many fields are concurrency-sensitive (`atomic_t`, `spinlock_t`, list/ring indices); packet sizing fields mix bytes, frames, and Q16.16 rate math, so unit discipline matters when tracing bugs.

## `sources/bpf-next/sound/usb/clock.c`
- Purpose: resolves UAC2/UAC3 clock topology and manages sample-rate read/set flows for UAC1/UAC2/UAC3 devices, including selector traversal and validity checks.
- Important symbols/configuration: descriptor unions `uac23_*`; `find_uac_clock_desc()` and `DEFINE_FIND_HELPER(...)` abstract descriptor lookup; `__uac_clock_find_source()` recursively walks source/selector/multiplier graphs with loop detection; `set_sample_rate_v1()`, `snd_usb_set_sample_rate_v2v3()`, `set_sample_rate_v2v3()`, `snd_usb_init_sample_rate()` implement protocol-specific programming.
- Dependencies/integration: relies on `helper.c` USB-control wrappers and descriptor search, `card.h` `audioformat`, `quirks.h` flags, and device-global `snd_usb_audio` state such as `autoclock`, `badd_profile`, and quirk bits; used by format-rate validation and endpoint prepare/setup.
- Risks/study notes: device quirks materially change behavior (Denon, MOTU, TEAC, ignore-clock-source paths); selector writeback/validation can fail on buggy firmware; recursive topology handling is defensive but only supports source/selector/multiplier, so other entity types remain out of scope.

## `sources/bpf-next/sound/usb/clock.h`
- Purpose: public interface for sample-rate initialization and UAC2/UAC3 clock-source/rate control.
- Important symbols/configuration: exports `snd_usb_init_sample_rate()`, `snd_usb_clock_find_source()`, `snd_usb_set_sample_rate_v2v3()`.
- Dependencies/integration: consumed by endpoint setup and format-rate parsing/validation code.
- Risks/study notes: header is intentionally narrow; most semantics live in `clock.c`, especially the distinction between “read-only/no-op” and “real rate applied”.

## `sources/bpf-next/sound/usb/endpoint.c`
- Purpose: transport engine for USB audio endpoints: URB allocation, packet sizing, callback dispatch, endpoint open/prepare/start/stop lifecycle, sync-feedback handling, and interface/clock refcounting.
- Important symbols/configuration: local endpoint states `EP_STATE_*`; refcount helpers `snd_usb_iface_ref`/`snd_usb_clock_ref`; packet-size logic in `synced_next_packet_size()`, `next_packet_size()`, `snd_usb_endpoint_next_packet_size()`; playback queueing via `snd_usb_queue_pending_output_urbs()`; URB completion in `snd_complete_urb()`; configuration in `data_ep_set_params()`, `sync_ep_set_params()`, `snd_usb_endpoint_set_params()`, `snd_usb_endpoint_prepare()`.
- Dependencies/integration: depends on `card.h` shared structs, `clock.h` for clock/sample-rate programming, `pcm.h` callback contracts, `helper.h` for interface lookup, and `quirks.h`; this is the execution layer used by PCM/substream code after format and clock selection.
- Risks/study notes: heavy concurrency surface across atomics, spinlocks, async URB completion, and mutex-protected setup; packet sizing mixes frames/bytes and implicit-feedback FIFO state; stop/release paths must avoid races with in-flight callbacks and shutdown/unlink handling.

## `sources/bpf-next/sound/usb/endpoint.h`
- Purpose: exported endpoint-management API for the ALSA USB audio stack.
- Important symbols/configuration: endpoint type constants `SND_USB_ENDPOINT_TYPE_DATA` and `SND_USB_ENDPOINT_TYPE_SYNC`; lifecycle APIs for add/open/close/set_params/prepare/start/stop/release; helper APIs for sync linkage, callbacks, packet sizing, and implicit-feedback output queueing.
- Dependencies/integration: bridges PCM/substream logic to the transport implementation in `endpoint.c`.
- Risks/study notes: callers must respect lifecycle ordering and balance open/start with close/stop; some functions assume caller-side synchronization or subsequent stop synchronization.

## `sources/bpf-next/sound/usb/fcp.c`
- Purpose: vendor-specific Focusrite Control Protocol driver exposing a hwdep control channel plus an ALSA “Level Meter” control, while leaving most device logic to user space.
- Important symbols/configuration: `struct fcp_data` stores protocol/session state, notification URB config, and meter control state; `fcp_usb()` implements request/ACK/response exchange with validation; ioctl handlers support init, arbitrary command pass-through, meter map, and meter labels; hwdep ops provide privileged open, ioctl, read, poll, release; `fcp_notify()` services interrupt notifications and command ACKs.
- Dependencies/integration: uses ALSA hwdep/control/mixer infrastructure, `uapi/sound/fcp.h` ABI, `usb_mixer_interface` ownership, and local mixer helpers; notification URB is attached to the mixer object and reinitialized on suspend/reconnect.
- Risks/study notes: kernel intentionally exposes raw-ish command access gated only by `CAP_SYS_RAWIO`; command filter blocks writes to flash segment 0 but otherwise trusts user-space protocol handling; meter-label TLV/state changes mutate control metadata dynamically, so tracing ctl notifications is important.

## `sources/bpf-next/sound/usb/fcp.h`
- Purpose: minimal declaration for Focusrite protocol initialization.
- Important symbols/configuration: exports `snd_fcp_init(struct usb_mixer_interface *mixer)`.
- Dependencies/integration: intended for mixer/probe code to opt devices into FCP support.
- Risks/study notes: all operational semantics are in `fcp.c`; this header is only a feature hook.

## `sources/bpf-next/sound/usb/format.c`
- Purpose: parses USB audio format descriptors and builds ALSA-visible PCM/DSD format and sample-rate capabilities for UAC1/UAC2/UAC3 altsettings.
- Important symbols/configuration: `parse_audio_format_i_type()` maps UAC type-I bits and subslot/bit widths to ALSA formats; `parse_audio_format_rates_v1()` and `parse_audio_format_rates_v2v3()` populate rate tables/ranges; device-specific filters include Presonus, Focusrite, Line6, Jabra, Creative, Roland/Edirol quirks; `snd_usb_parse_audio_format()` / `_v3()` are the public entrypoints.
- Dependencies/integration: relies on `card.h` `audioformat`, `helper.h` descriptor/control helpers, `clock.h` for UAC2/UAC3 clock source/rate validation, and `quirks.h` DSD/endianness/device-specific behavior; feeds endpoint and PCM capability setup.
- Risks/study notes: many rate paths are firmware-workaround driven; UAC2/UAC3 parsing can intentionally perform active device programming (`snd_usb_set_sample_rate_v2v3`) during validation; `stream` parameters are present on public APIs but unused in visible code.

## `sources/bpf-next/sound/usb/format.h`
- Purpose: format-parser API for UAC1/2 and UAC3 descriptors.
- Important symbols/configuration: exports `snd_usb_parse_audio_format()` and `snd_usb_parse_audio_format_v3()`.
- Dependencies/integration: used by descriptor-scanning/probe logic to populate `audioformat` entries.
- Risks/study notes: callers must provide already-located class-specific descriptors and a writable `audioformat`.

## `sources/bpf-next/sound/usb/helper.c`
- Purpose: small shared utilities for descriptor walking, safe USB control transfers, interface lookup, and datainterval parsing.
- Important symbols/configuration: `snd_usb_combine_bytes()`, `snd_usb_find_desc()`, `snd_usb_find_csint_desc()`, `snd_usb_ctl_msg()`, `snd_usb_parse_datainterval()`, `snd_usb_get_host_interface()`, control-interface mapping helpers.
- Dependencies/integration: `snd_usb_ctl_msg()` wraps `usb_control_msg()` with heap-buffer copying to avoid stack DMA and calls a quirk hook afterward; descriptor helpers are used throughout clock/format/probe code.
- Risks/study notes: `snd_usb_add_ctrl_interface_link()` assumes `usb_ifnum_to_if(dev, ctrlif)` succeeds; `snd_usb_ctl_msg()` copies data back unconditionally after transfers, so callers should rely on returned status for validity.

## `sources/bpf-next/sound/usb/helper.h`
- Purpose: declarations/macros for USB-audio helper routines and descriptor accessors.
- Important symbols/configuration: accessor macros `get_iface_desc`, `get_endpoint`, `get_ep_desc`, `get_cfg_desc`; inline `snd_usb_ctrl_intf()` returns interface number from a host-interface object.
- Dependencies/integration: included nearly everywhere in this subset; also declares external validation helpers implemented elsewhere.
- Risks/study notes: macro-based descriptor access means no bounds checking by itself; safe use depends on caller validation.

## `sources/bpf-next/sound/usb/hiface/Makefile`
- Purpose: Kbuild wiring for the standalone `snd-usb-hiface` driver.
- Important symbols/configuration: module object is composed from `chip.o` and `pcm.o`; build gated by `CONFIG_SND_USB_HIFACE`.
- Dependencies/integration: separate from the generic `sound/usb` stack; produces a dedicated module.
- Risks/study notes: minimal build surface suggests this driver is self-contained and not layered on the generic ALSA USB audio engine.

## `sources/bpf-next/sound/usb/hiface/chip.c`
- Purpose: USB probe/disconnect/module glue for M2Tech hiFace-compatible USB-SPDIF devices.
- Important symbols/configuration: module params `index`, `id`, `enable`; `hiface_vendor_quirk` carries device name and extra-rate flag; `hiface_chip_probe()` resets interface, allocates ALSA card, initializes PCM, and registers the card; `device_table` enumerates vendor/product-specific names.
- Dependencies/integration: depends on `pcm.c` for the actual streaming implementation and ALSA card registration APIs; installs a plain `usb_driver`.
- Risks/study notes: probe force-sets interface `0:0` before card creation; `driver_info` stores pointers to static compound literals, which is fine here because storage duration is static but worth noting when auditing.

## `sources/bpf-next/sound/usb/hiface/chip.h`
- Purpose: private shared chip state for the hiFace driver.
- Important symbols/configuration: `struct hiface_chip` holds `usb_device`, `snd_card`, and `pcm_runtime`.
- Dependencies/integration: included by hiFace probe and PCM implementation.
- Risks/study notes: intentionally tiny; most runtime behavior is delegated to `pcm.c`.

## `sources/bpf-next/sound/usb/hiface/pcm.c`
- Purpose: playback-only PCM engine for hiFace USB-SPDIF devices, using bulk URBs and device-specific sample-rate control messages.
- Important symbols/configuration: fixed transport sizing (`PCM_N_URBS`, `PCM_PACKET_SIZE`, `PCM_BUFFER_SIZE`); `pcm_runtime` tracks playback stream state, panic flag, URBs, and wait queues; `hiface_pcm_set_rate()` translates ALSA rates to vendor request values; `hiface_pcm_out_urb_handler()` refills and resubmits URBs; ALSA ops are implemented by `hiface_pcm_open/close/prepare/trigger/pointer`.
- Dependencies/integration: coupled to hiFace `chip.c`; uses `usb_control_msg_send()` for rate selection and `usb_fill_bulk_urb()` for streaming, not the generic USB-audio endpoint layer.
- Risks/study notes: only `SNDRV_PCM_FORMAT_S32_LE` stereo is exposed; “panic” is a coarse fatal state after URB failure; period accounting compares byte counters against `runtime->period_size`, which is ALSA frames, so this path deserves careful unit review when debugging timing.

## `sources/bpf-next/sound/usb/hiface/pcm.h`
- Purpose: hiFace PCM public-private interface.
- Important symbols/configuration: exports `hiface_pcm_init()` and `hiface_pcm_abort()`.
- Dependencies/integration: used by hiFace probe/disconnect code.
- Risks/study notes: interface surface is intentionally narrow; stream ownership remains entirely in `pcm.c`.

## `sources/bpf-next/sound/usb/implicit.c`
- Purpose: detects and wires implicit-feedback relationships between playback/capture endpoints, both generically and via vendor quirks.
- Important symbols/configuration: quirk types `IMPLICIT_FB_*`; per-device quirk tables for playback/capture; helpers such as `add_implicit_fb_sync_ep()`, `add_generic_uac2_implicit_fb()`, Roland/Pioneer special cases, and `snd_usb_find_implicit_fb_sync_format()` for selecting a matching sync-side `audioformat`.
- Dependencies/integration: depends on `audioformat` metadata from parsing, USB descriptor helpers, and PCM helpers like `snd_usb_pcm_has_fixed_rate(subs)`; feeds endpoint open/setup by annotating `audioformat.sync_*` and `implicit_fb`.
- Risks/study notes: behavior is heavily topology- and vendor-dependent; sync-format matching scores only by format/rate/channels and may fall back to the target format for shared altsettings; visible code assumes adjacent interfaces for some generic cases.

## `sources/bpf-next/sound/usb/implicit.h`
- Purpose: public entrypoints for implicit-feedback parsing and sync-format lookup.
- Important symbols/configuration: exports `snd_usb_parse_implicit_fb_quirk()` and `snd_usb_find_implicit_fb_sync_format()`.
- Dependencies/integration: used during descriptor parsing and later stream setup.
- Risks/study notes: lookup API returns a pointer into existing format lists, so lifetime is owned elsewhere.

## `sources/bpf-next/sound/usb/line6/Kconfig`
- Purpose: Kconfig definitions for the Line 6 USB driver family and per-device modules.
- Important symbols/configuration: base `SND_USB_LINE6` selects `SND_RAWMIDI`, `SND_PCM`, `SND_HWDEP`; device modules `SND_USB_POD`, `SND_USB_PODHD`, `SND_USB_TONEPORT`, `SND_USB_VARIAX` each select the base and document supported features.
- Dependencies/integration: determines which submodules in `line6/Makefile` are built and which ALSA subsystems are pulled in.
- Risks/study notes: help text implies mixed control/MIDI/PCM functionality, which matches the layered code split in the directory.

## `sources/bpf-next/sound/usb/line6/Makefile`
- Purpose: Kbuild composition for the shared Line 6 core and per-device frontends.
- Important symbols/configuration: common core `snd-usb-line6-y` includes capture/driver/midi/midibuf/pcm/playback; per-device modules add `pod.o`, `podhd.o`, `toneport.o`, `variax.o`.
- Dependencies/integration: each device module depends on the shared core module objects and corresponding Kconfig symbol.
- Risks/study notes: shared core means bugs in transport/MIDI/PCM helpers can affect all Line 6 device families.

## `sources/bpf-next/sound/usb/line6/capture.c`
- Purpose: Line 6 PCM capture-side URB management, ALSA capture ops, buffer copying, and period notification.
- Important symbols/configuration: `submit_audio_in_urb()` and `line6_submit_audio_in_all_urbs()` manage iso IN URBs; `line6_capture_copy()` writes frames into the ALSA ring; `audio_in_callback()` handles received packets, stores “previous frame” state, and resubmits unless shutting down; `snd_line6_capture_ops` hooks into shared PCM helpers.
- Dependencies/integration: uses shared `snd_line6_pcm` state from `pcm.h`, generic Line 6 transport from `driver.h`, and common hw_params/prepare/trigger/pointer helpers in `line6/pcm.c`.
- Risks/study notes: callback contains explicit assumptions `LINE6_ISO_PACKETS == 1`; lock is dropped/reacquired around `snd_pcm_period_elapsed()`, so state invariants across that transition matter.

## `sources/bpf-next/sound/usb/line6/capture.h`
- Purpose: declarations for Line 6 capture helpers and ALSA ops.
- Important symbols/configuration: exports `snd_line6_capture_ops`, URB creation/submission helpers, and buffer/period helper routines.
- Dependencies/integration: shared between capture implementation and generic Line 6 PCM code.
- Risks/study notes: API is internal to the Line 6 core; semantics depend on `snd_line6_pcm` locking conventions.

## `sources/bpf-next/sound/usb/line6/driver.c`
- Purpose: shared Line 6 device framework for probe/disconnect, control-message transport, async message reception, hwdep buffering, startup work, and suspend/resume.
- Important symbols/configuration: `line6_send_raw_message*()`, `line6_read_data()`, `line6_write_data()`, `line6_start_listen()/stop_listen()`, `line6_probe()`, `line6_disconnect()`, hwdep ops for non-MIDI devices, and `line6_init_cap_control()` for control endpoint setup.
- Dependencies/integration: central owner of `struct usb_line6`; interacts with MIDI, PCM, and device-specific frontends via callbacks (`process_message`, `disconnect`, `startup`, `private_init`).
- Risks/study notes: transport path chooses interrupt vs bulk based on capability bits; several routines use fallback endpoint properties if descriptors are unavailable; async raw-message sending frees only the wrapper, not necessarily caller-owned buffers, so ownership tracing is important.

## `sources/bpf-next/sound/usb/line6/driver.h`
- Purpose: shared constants, device capability model, and core `usb_line6` state structure for the Line 6 family.
- Important symbols/configuration: transport constants (`LINE6_TIMEOUT`, fallback packet sizes, MIDI framing constants), capability bits `LINE6_CAP_*`, `struct line6_properties`, and `struct usb_line6` containing card, URB, message FIFO, MIDI/PCM pointers, and callback hooks.
- Dependencies/integration: included across all Line 6 sources; defines the contract device-specific drivers must fill.
- Risks/study notes: `usb_line6` mixes transport, ALSA, and message-buffering state; concurrency analysis needs both workqueue and URB callback paths.

## `sources/bpf-next/sound/usb/line6/midi.c`
- Purpose: RawMIDI bridge for Line 6 devices that expose control traffic as MIDI-like USB messages.
- Important symbols/configuration: `line6_midi_receive()` forwards incoming bytes to ALSA; `line6_midi_transmit()` moves bytes from ALSA to internal buffer and then to async USB URBs; `send_midi_async()` allocates/submits interrupt URBs; rawmidi input/output ops wire open/trigger/drain behavior.
- Dependencies/integration: built on `usb_line6`, `snd_line6_midi`, and the `midibuf` ring/parser helpers; initialized by `line6_init_midi()`.
- Risks/study notes: transmit pipeline is serialized by `line6midi->lock` and `num_active_send_urbs`; completion path wakes drain waiters only when active send count reaches zero.

## `sources/bpf-next/sound/usb/line6/midi.h`
- Purpose: declarations and state struct for the Line 6 MIDI subsystem.
- Important symbols/configuration: `struct snd_line6_midi` holds substream pointers, active-send count, spinlock, wait queue, and in/out `midi_buffer`s; exports `line6_init_midi()` and `line6_midi_receive()`.
- Dependencies/integration: shared between the Line 6 driver core and MIDI implementation.
- Risks/study notes: ownership of `substream_receive`/`substream_transmit` is driven by ALSA trigger/open paths, not reference-counted.

## `sources/bpf-next/sound/usb/line6/midibuf.c`
- Purpose: circular-buffer plus MIDI message framing parser for Line 6 control/MIDI traffic.
- Important symbols/configuration: tracks ring positions and running-status state; `line6_midibuf_write()` optionally strips trailing active-sense; `line6_midibuf_read()` reconstructs complete MIDI messages, including repeated running status and RX-side command normalization (`0xb2/0xc2/0xf2` to channel 0 variants); `line6_midibuf_ignore()` drops bytes after overflow/partial handling.
- Dependencies/integration: used by both receive and transmit sides in `midi.c` and message receive path in `driver.c`.
- Risks/study notes: parser behavior depends on `split` mode and can return 0 for incomplete commands; buffer arithmetic is manual and worth unit-focused review around wraparound and running-status replay.

## `sources/bpf-next/sound/usb/line6/midibuf.h`
- Purpose: public declarations for the Line 6 MIDI buffer/parser helper.
- Important symbols/configuration: read-mode constants `LINE6_MIDIBUF_READ_TX` / `_RX`; `struct midi_buffer` state layout; APIs for init/reset/read/write/ignore/destroy and free/used byte counts.
- Dependencies/integration: included by `midi.c` and `driver.h`.
- Risks/study notes: this is a low-level utility; callers are responsible for locking.

## `sources/bpf-next/sound/usb/line6/pcm.c`
- Purpose: shared PCM framework for Line 6 devices, covering stream acquire/release, trigger/prepare/hw_params/pointer helpers, buffer lifecycle, mixer controls, URB cleanup, and PCM object creation.
- Important symbols/configuration: state-sharing model via `LINE6_STREAM_*` and `LINE6_FLAG_*`; stream start/stop in `line6_stream_start()/stop()`; duplex resource management in `line6_pcm_acquire()/release()`; ALSA helpers `snd_line6_trigger()`, `snd_line6_hw_params()`, `snd_line6_hw_free()`, `snd_line6_prepare()`; mixer controls for playback volume and impulse response behavior.
- Dependencies/integration: coordinates capture/playback URB code, generic `usb_line6` transport, and device-specific PCM properties; device frontends call `line6_init_pcm()`.
- Risks/study notes: this layer multiplexes ALSA PCM, software monitoring, impulse response, and capture-helper modes onto one transport; stop paths depend on unlink-and-wait behavior rather than hard ownership isolation.

## `sources/bpf-next/sound/usb/line6/pcm.h`
- Purpose: shared PCM type/constant definitions and exported helpers for Line 6 devices.
- Important symbols/configuration: transport sizing constants (`LINE6_ISO_PACKETS`, `LINE6_ISO_INTERVAL`), stream-type enums, `line6_pcm_properties`, `line6_pcm_stream`, and `snd_line6_pcm`.
- Dependencies/integration: consumed by capture/playback/device-specific Line 6 code and generic driver core.
- Risks/study notes: comments explain the multi-consumer stream-sharing model; understanding `opened` vs `running` bitsets is key before tracing any Line 6 PCM bug.
