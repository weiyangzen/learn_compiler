# Research: sources/bpf-next/sound/usb/format.c

Source group: `group-004404-d65c3ece7f42`
Grouped report: `Docs/researches/groups/group-004404-d65c3ece7f42_research.md`

## `sources/bpf-next/sound/usb/format.c`
- Purpose: parses USB audio format descriptors and builds ALSA-visible PCM/DSD format and sample-rate capabilities for UAC1/UAC2/UAC3 altsettings.
- Important symbols/configuration: `parse_audio_format_i_type()` maps UAC type-I bits and subslot/bit widths to ALSA formats; `parse_audio_format_rates_v1()` and `parse_audio_format_rates_v2v3()` populate rate tables/ranges; device-specific filters include Presonus, Focusrite, Line6, Jabra, Creative, Roland/Edirol quirks; `snd_usb_parse_audio_format()` / `_v3()` are the public entrypoints.
- Dependencies/integration: relies on `card.h` `audioformat`, `helper.h` descriptor/control helpers, `clock.h` for UAC2/UAC3 clock source/rate validation, and `quirks.h` DSD/endianness/device-specific behavior; feeds endpoint and PCM capability setup.
- Risks/study notes: many rate paths are firmware-workaround driven; UAC2/UAC3 parsing can intentionally perform active device programming (`snd_usb_set_sample_rate_v2v3`) during validation; `stream` parameters are present on public APIs but unused in visible code.
