# Research: sources/bpf-next/sound/usb/hiface/chip.c

Source group: `group-004404-d65c3ece7f42`
Grouped report: `Docs/researches/groups/group-004404-d65c3ece7f42_research.md`

## `sources/bpf-next/sound/usb/hiface/chip.c`
- Purpose: USB probe/disconnect/module glue for M2Tech hiFace-compatible USB-SPDIF devices.
- Important symbols/configuration: module params `index`, `id`, `enable`; `hiface_vendor_quirk` carries device name and extra-rate flag; `hiface_chip_probe()` resets interface, allocates ALSA card, initializes PCM, and registers the card; `device_table` enumerates vendor/product-specific names.
- Dependencies/integration: depends on `pcm.c` for the actual streaming implementation and ALSA card registration APIs; installs a plain `usb_driver`.
- Risks/study notes: probe force-sets interface `0:0` before card creation; `driver_info` stores pointers to static compound literals, which is fine here because storage duration is static but worth noting when auditing.
