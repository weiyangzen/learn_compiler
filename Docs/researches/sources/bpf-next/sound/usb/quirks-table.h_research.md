# Research: sources/bpf-next/sound/usb/quirks-table.h

Source group: `group-004410-5d41ea101bd5`
Grouped report: `Docs/researches/groups/group-004410-5d41ea101bd5_research.md`

## `sources/bpf-next/sound/usb/quirks-table.h`
Purpose: declarative USB audio quirk inventory feeding the driver’s USB ID table. It maps VID/PID and interface-match patterns to `struct snd_usb_audio_quirk` payloads so probe-time code can override broken descriptors, expose fixed PCM/MIDI endpoints, ignore unstable interfaces, or enable autodetection.

Important symbols/configuration: `USB_DEVICE_VENDOR_SPEC`, `USB_AUDIO_DEVICE`, `QUIRK_DRIVER_INFO`, and the `QUIRK_DATA_*` macros form a small DSL for building entries; `QUIRK_DATA_COMPOSITE` plus `QUIRK_COMPOSITE_END` model multi-interface devices. The file contains both exact per-device descriptors and broader catch-all rules, notably Yamaha/Roland vendor-specific autodetect fallbacks and many fixed `audioformat` definitions with hardcoded rates, channels, endpoints, sync behavior, and sometimes implicit-feedback semantics.

Dependencies/integration: relies on enum values and structs from `usbaudio.h` (`QUIRK_*`, `snd_usb_audio_quirk`) plus `audioformat`/MIDI endpoint structs consumed by `quirks.c`. `snd_usb_create_quirk()` dispatches based on `.type`, and `stream.c`/endpoint setup later consume the fixed-format entries.

Risks/study notes: this is high-maintenance, ABI-sensitive data. Errors in interface number, endpoint address, `altset_idx`, rate tables, sync endpoint, or match breadth can bind the wrong interface or create unusable streams. Composite entries frequently depend on claim order and on vendor-specific interfaces not changing across firmware revisions. Catch-all vendor rules reduce churn but increase the chance of false-positive matches if future devices reuse interface patterns.
