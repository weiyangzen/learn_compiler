# Research: sources/bpf-next/sound/hda/codecs/realtek/alc861vd.c

Source group: `group-004222-f08ba3bfad41`
Grouped report: `Docs/researches/groups/group-004222-f08ba3bfad41_research.md`

## `sources/bpf-next/sound/hda/codecs/realtek/alc861vd.c`
Variant driver for ALC660-VD/ALC861-VD, described as based on ALC882 with an independent DAC. Important symbols are `alc861vd_parse_auto_config()`, `alc861vd_fixup_dallas()` which overrides pin caps to exclude `VREF80`, `alc660vd_fixup_asus_gpio1()` which forces GPIO1 handling, and `alc861vd_probe()` which uses `alc_eapd_shutup` and configures beep on mixer NID `0x0b`. Dependencies are again the shared Realtek helper layer plus HDA fixup APIs. Study note: this file is structurally similar to `alc880`/`alc882` style drivers but carries only two quirks, so most behavior is inherited rather than bespoke; the main regression risk is pin-cap override correctness.
