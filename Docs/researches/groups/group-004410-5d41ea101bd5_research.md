## `sources/bpf-next/sound/usb/quirks-table.h`
Purpose: declarative USB audio quirk inventory feeding the driver’s USB ID table. It maps VID/PID and interface-match patterns to `struct snd_usb_audio_quirk` payloads so probe-time code can override broken descriptors, expose fixed PCM/MIDI endpoints, ignore unstable interfaces, or enable autodetection.

Important symbols/configuration: `USB_DEVICE_VENDOR_SPEC`, `USB_AUDIO_DEVICE`, `QUIRK_DRIVER_INFO`, and the `QUIRK_DATA_*` macros form a small DSL for building entries; `QUIRK_DATA_COMPOSITE` plus `QUIRK_COMPOSITE_END` model multi-interface devices. The file contains both exact per-device descriptors and broader catch-all rules, notably Yamaha/Roland vendor-specific autodetect fallbacks and many fixed `audioformat` definitions with hardcoded rates, channels, endpoints, sync behavior, and sometimes implicit-feedback semantics.

Dependencies/integration: relies on enum values and structs from `usbaudio.h` (`QUIRK_*`, `snd_usb_audio_quirk`) plus `audioformat`/MIDI endpoint structs consumed by `quirks.c`. `snd_usb_create_quirk()` dispatches based on `.type`, and `stream.c`/endpoint setup later consume the fixed-format entries.

Risks/study notes: this is high-maintenance, ABI-sensitive data. Errors in interface number, endpoint address, `altset_idx`, rate tables, sync endpoint, or match breadth can bind the wrong interface or create unusable streams. Composite entries frequently depend on claim order and on vendor-specific interfaces not changing across firmware revisions. Catch-all vendor rules reduce churn but increase the chance of false-positive matches if future devices reuse interface patterns.

## `sources/bpf-next/sound/usb/quirks.c`
Purpose: executable quirk engine for ALSA USB audio. It interprets table entries, performs boot/setup handshakes for non-compliant devices, filters altsettings, adjusts runtime stream behavior, and manages quirk flag lookup/parsing.

Important symbols/configuration: `snd_usb_create_quirk()` dispatches quirk types through `quirk_funcs[]`; key handlers are `create_composite_quirk()`, `create_standard_audio_quirk()`, `create_fixed_stream_quirk()`, `create_uaxx_quirk()`, and `create_autodetect_quirk()`. Boot-time device-specific code is centralized in `snd_usb_apply_boot_quirk()` and `snd_usb_apply_boot_quirk_once()`. Runtime format and endpoint tweaks live in `snd_usb_set_format_quirk()`, `snd_usb_select_mode_quirk()`, `snd_usb_endpoint_start_quirk()`, `snd_usb_audioformat_attributes_quirk()`, and `snd_usb_interface_dsd_format_quirks()`. Driver behavior flags are described by `quirk_flags_table[]`, `snd_usb_audio_quirk_flag_names[]`, `snd_usb_init_quirk_flags_table()`, and module-string parsing in `snd_usb_init_quirk_flags_parse_string()`.

Dependencies/integration: heavily depends on the USB core, ALSA core, and helpers from `stream.c`, `endpoint.*`, `pcm.*`, `midi*.h`, `clock.h`, `helper.h`, and `usbaudio.h`. It is the bridge between declarative entries in `quirks-table.h` and actual stream/mixer/MIDI creation.

Risks/study notes: many paths send vendor control transfers with magic constants and assume descriptor layouts or packet sizes; regressions are easy when firmware changes. `create_fixed_stream_quirk()` duplicates embedded format/rate data and validates only a narrow set of invariants. Boot quirks often mutate live device state and sometimes intentionally abort probe (`-ENODEV`, `-EAGAIN`) to force re-enumeration. The module-param parser appears to process only one `|`-separated token per matched entry because it `break`s inside the inner loop after each parsed flag, which is worth auditing if multi-flag strings are expected.

## `sources/bpf-next/sound/usb/quirks.h`
Purpose: public quirk API for the USB audio driver subtree.

Important symbols/configuration: declares probe-time quirk creation (`snd_usb_create_quirk`), interface/boot quirks, format/endian checks, endpoint/control-message quirks, DSD/mode helpers, attribute adjustment, and quirk-flag initialization/name lookup functions.

Dependencies/integration: consumed by `quirks.c`, `stream.c`, and other driver modules needing quirk behavior without exposing implementation details. Forward declarations keep the header lightweight.

Risks/study notes: this header is stable glue; any signature change ripples across probe, stream, and endpoint code. It also exposes the quirk-flag string/name conversion interface used for debug and module parameter parsing.

## `sources/bpf-next/sound/usb/stream.c`
Purpose: parses USB audio streaming interfaces into ALSA PCM stream objects and `audioformat` records, wires endpoints, creates channel-map controls, and supports UAC1/UAC2/UAC3/BADD variants.

Important symbols/configuration: lifecycle helpers `audioformat_free()`, `free_substream()`, `snd_usb_audio_stream_free()`, `snd_usb_audio_pcm_free()`, and `snd_usb_init_substream()` manage ownership. `snd_usb_add_audio_stream()` merges formats by endpoint or allocates new `snd_usb_stream`/PCM devices. Channel-map support comes from `convert_chmap()`, `convert_chmap_v3()`, `add_chmap()`, and the `usb_chmap_ctl_*` callbacks. Parsing is split across `parse_uac_endpoint_attributes()`, terminal lookup helpers, `audio_format_alloc_init()`, `snd_usb_get_audioformat_uac12()`, `snd_usb_get_audioformat_uac3()`, `__snd_usb_parse_audio_interface()`, and `snd_usb_parse_audio_interface()`.

Dependencies/integration: depends on `quirks.h` for altsetting filtering and per-format attribute tweaks, on format/clock/helper code for descriptor parsing and sample-rate setup, on endpoint code for endpoint registration, and on power/media support for UAC3 power domains and media graph cleanup.

Risks/study notes: descriptor parsing is defensive but still complex; malformed lengths or wrong protocol tagging can silently skip interfaces. The code intentionally parses PCM first and then non-PCM formats, which matters for mixed-format devices. Probe-time `usb_set_interface()` side effects are conditioned by quirk flags like `SKIP_IFACE_SETUP` and `SET_IFACE_FIRST`, so studying failures requires tracking both descriptor parsing and later interface reconfiguration. The UAC3 path is more stateful because it issues control requests to fetch cluster descriptors and may allocate power-domain metadata.

## `sources/bpf-next/sound/usb/stream.h`
Purpose: minimal stream-layer interface.

Important symbols/configuration: exports `snd_usb_parse_audio_interface()` and `snd_usb_add_audio_stream()`.

Dependencies/integration: included by quirk/probe code that needs to parse a standard audio interface or manually register a fixed-format stream.

Risks/study notes: intentionally small API surface; most behavior lives in `stream.c`. Ownership of `audioformat` objects passed into `snd_usb_add_audio_stream()` is important because the stream list assumes responsibility for freeing them after successful insertion.

## `sources/bpf-next/sound/usb/usbaudio.h`
Purpose: core shared definitions for the ALSA USB audio driver: device identity macros, top-level driver state, quirk enums/flags, and common helpers.

Important symbols/configuration: `USB_ID`, `USB_ID_VENDOR`, `USB_ID_PRODUCT` normalize VID/PID handling. `struct snd_usb_audio` is the central per-device object carrying USB device/card pointers, interface tracking, stream/mixer/MIDI lists, quirk type/flags, setup/module-param state, suspend/accounting fields, and control-interface mappings. `enum quirk_type` and `struct snd_usb_audio_quirk` define the table-driven quirk ABI. The `QUIRK_TYPE_*` enum plus `QUIRK_FLAG_*` macros define behavior flags later consumed across probe, stream, clock, mixer, and endpoint logic. `DEFINE_CLASS(snd_usb_lock, ...)` adds cleanup-style shutdown locking.

Dependencies/integration: included nearly everywhere in this subtree; `quirks-table.h` and `quirks.c` both depend on the quirk definitions, while `stream.c` consumes `snd_usb_audio` fields and flag bits.

Risks/study notes: this header is structural infrastructure. Changing `enum quirk_type` ordering or `QUIRK_TYPE_*` numbering affects table encoding and quirk-flag name mapping; the comment explicitly warns that the flag-name array must stay in sync. The central struct mixes runtime state, configuration, and lists, so code must respect ownership and suspend/shutdown coordination.

## `sources/bpf-next/sound/usb/usx2y/Makefile`
Purpose: Kbuild manifest for the `usx2y` family drivers.

Important symbols/configuration: defines object composition for `snd-usb-usx2y`, `snd-usb-us122l`, and `snd-usb-us144mkii`, then conditionally builds them via `CONFIG_SND_USB_USX2Y`, `CONFIG_SND_USB_US122L`, and `CONFIG_SND_USB_US144MKII`.

Dependencies/integration: connects source files in this subdirectory to kernel configuration and final module/object names.

Risks/study notes: build wiring is straightforward, but module/object naming matters because probe tables and module aliases are derived from these outputs.

## `sources/bpf-next/sound/usb/usx2y/us122l.c`
Purpose: standalone ALSA USB driver for TASCAM US-122L/US-144/US-122MKII-class hardware using a custom `usb_stream` transport path rather than the generic `snd-usb-audio` stream layer.

Important symbols/configuration: module params `index`, `id`, `enable` select card slots. `US122L_FLAG_US144` alters probe/runtime behavior. `us122l_create_usbmidi()` and `us144_create_usbmidi()` synthesize MIDI quirks with fixed endpoints. `pt_info_set()` sends vendor control commands. The hwdep/mmap/poll/ioctl path (`usb_stream_hwdep_*`) exposes the USB stream ring/buffer control to userspace and arbitrates master/slave access. Stream control lives in `us122l_start()`, `us122l_stop()`, and `us122l_set_sample_rate()`. Card/probe lifecycle is managed by `usx2y_create_card()`, `us122l_create_card()`, `snd_us122l_probe()`, `snd_us122l_disconnect()`, `snd_us122l_suspend()`, and `snd_us122l_resume()`. `snd_us122l_usb_id_table` matches supported PIDs, and `snd_us122l_usb_driver` registers the USB driver.

Dependencies/integration: directly includes local `usb_stream.c`, and uses ALSA card/hwdep/PCM APIs plus the shared USB MIDI layer from `../midi.h`. It is built separately from the generic quirk-based path and keeps its own `struct us122l` state.

Risks/study notes: this driver mixes kernel-stream control with a userspace hwdep ABI, so buffer sizing, mmap offsets, and master/slave synchronization are critical. `us122l_start()` hardcodes supported frame size and stream parameters; unsupported rates or EHCI/high-speed cases for US-144 are rejected. Resume assumes `us122l->sk.s` is present when restoring sample rate, so teardown/resume ordering is important. Including `usb_stream.c` directly makes this translation unit tightly coupled to that implementation.

## `sources/bpf-next/sound/usb/usx2y/us122l.h`
Purpose: private state and constants for the `us122l` family driver.

Important symbols/configuration: `struct us122l` stores device pointer, card index, embedded `usb_stream_kernel`, synchronization and ownership fields (`mutex`, `first`, `master`, `slave`), MIDI list head, and the `is_us144` variant flag. Macros define supported product IDs and the `US122L(card)` cast helper.

Dependencies/integration: consumed by `us122l.c`; ties ALSA card private data to the driver-specific runtime state.

Risks/study notes: small but ABI-relevant within the driver. The state model assumes one active stream object and manual tracking of first/master/slave file handles, so misuse of these fields would affect hwdep access semantics.
