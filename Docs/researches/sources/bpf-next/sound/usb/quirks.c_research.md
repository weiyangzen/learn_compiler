# Research: sources/bpf-next/sound/usb/quirks.c

Source group: `group-004410-5d41ea101bd5`
Grouped report: `Docs/researches/groups/group-004410-5d41ea101bd5_research.md`

## `sources/bpf-next/sound/usb/quirks.c`
Purpose: executable quirk engine for ALSA USB audio. It interprets table entries, performs boot/setup handshakes for non-compliant devices, filters altsettings, adjusts runtime stream behavior, and manages quirk flag lookup/parsing.

Important symbols/configuration: `snd_usb_create_quirk()` dispatches quirk types through `quirk_funcs[]`; key handlers are `create_composite_quirk()`, `create_standard_audio_quirk()`, `create_fixed_stream_quirk()`, `create_uaxx_quirk()`, and `create_autodetect_quirk()`. Boot-time device-specific code is centralized in `snd_usb_apply_boot_quirk()` and `snd_usb_apply_boot_quirk_once()`. Runtime format and endpoint tweaks live in `snd_usb_set_format_quirk()`, `snd_usb_select_mode_quirk()`, `snd_usb_endpoint_start_quirk()`, `snd_usb_audioformat_attributes_quirk()`, and `snd_usb_interface_dsd_format_quirks()`. Driver behavior flags are described by `quirk_flags_table[]`, `snd_usb_audio_quirk_flag_names[]`, `snd_usb_init_quirk_flags_table()`, and module-string parsing in `snd_usb_init_quirk_flags_parse_string()`.

Dependencies/integration: heavily depends on the USB core, ALSA core, and helpers from `stream.c`, `endpoint.*`, `pcm.*`, `midi*.h`, `clock.h`, `helper.h`, and `usbaudio.h`. It is the bridge between declarative entries in `quirks-table.h` and actual stream/mixer/MIDI creation.

Risks/study notes: many paths send vendor control transfers with magic constants and assume descriptor layouts or packet sizes; regressions are easy when firmware changes. `create_fixed_stream_quirk()` duplicates embedded format/rate data and validates only a narrow set of invariants. Boot quirks often mutate live device state and sometimes intentionally abort probe (`-ENODEV`, `-EAGAIN`) to force re-enumeration. The module-param parser appears to process only one `|`-separated token per matched entry because it `break`s inside the inner loop after each parsed flag, which is worth auditing if multi-flag strings are expected.
