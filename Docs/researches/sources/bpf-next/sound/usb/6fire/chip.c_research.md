# Research: sources/bpf-next/sound/usb/6fire/chip.c

Source group: `group-004403-c68c11c4f780`
Grouped report: `Docs/researches/groups/group-004403-c68c11c4f780_research.md`

## `sources/bpf-next/sound/usb/6fire/chip.c`
- Purpose: module entrypoint and device lifecycle for the 6Fire driver, coordinating firmware load, ALSA card creation, and child runtime initialization.
- Important symbols: module params `index[]`, `id[]`, `enable[]`; `usb6fire_chip_probe()` handles multi-interface deduplication plus staged init `fw -> comm -> midi -> pcm -> control -> snd_card_register`; `usb6fire_chip_disconnect()` tears down after last interface; `usb6fire_chip_abort()` and `usb6fire_card_free()` delegate to subsystems.
- Dependencies/config: depends on local runtime modules plus USB/ALSA core; uses `register_mutex` and shared `chips[]` registry to merge interfaces.
- Integration role: central owner of `struct sfire_chip`, exposing it as `card->private_data` and as `usb_set_intfdata()`.
- Risks: `enable[]` is declared but not consulted in probe; init ordering is strict because later subsystems assume earlier ones exist; disconnect relies on `intf_count` correctness across multiple interfaces.
- Study notes: firmware cold-start path returns `0` after upload without creating a card, so re-enumeration/probe is expected.
