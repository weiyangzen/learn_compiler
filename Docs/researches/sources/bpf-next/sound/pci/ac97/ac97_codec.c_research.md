# Research: sources/bpf-next/sound/pci/ac97/ac97_codec.c

Source group: `group-004233-f42b23efe6fd`
Grouped report: `Docs/researches/groups/group-004233-f42b23efe6fd_research.md`

## `sources/bpf-next/sound/pci/ac97/ac97_codec.c`
Purpose: central ALSA AC97 codec framework. It handles codec/bus creation, register read/write/cache helpers, vendor/codec identification, mixer/control construction, S/PDIF handling, power management, resume/suspend, and board-specific quirks.

Important symbols/configuration: vendor and codec ID tables (`snd_ac97_codec_id_vendors`, `snd_ac97_codec_ids`), low-level I/O helpers `snd_ac97_write/read/update/update_bits`, bus constructor `snd_ac97_bus()`, codec constructor `snd_ac97_mixer()`, mixer builders `snd_ac97_mixer_build()` and `snd_ac97_modem_build()`, power helpers `snd_ac97_powerdown()` / `update_power_regs()`, and quirk application via `snd_ac97_tune_hardware()`. Module params include `enable_loopback` and optional `power_save`.

Dependencies/integration: depends on ALSA core/control/PCM APIs, `sound/ac97_codec.h`, `ac97_id.h`, and `ac97_patch.c` for vendor-specific patch callbacks. PCI drivers use this file as shared infrastructure to instantiate codec devices on an `snd_ac97_bus`. It also registers per-codec `struct device` objects on `ac97_bus_type`.

Risks: this file is extremely stateful. Register validity is codec-specific, paging is mutex-protected but easy to misuse, and resume/power logic assumes cached register state is accurate. `snd_ac97_read_cache()` visibly does not set `reg_accessed` after a read because the `set_bit()` is commented out, which affects later restore logic and may be intentional but is easy to misread. Mixer auto-probing writes test patterns into hardware registers to discover capabilities, so broken codecs can misbehave under probing. Quirk handlers can rename/remove/rebind mixer controls after generic creation, making control topology data-dependent.

Study notes: read in four passes: register/cache primitives, mixer-control templates, codec bring-up in `snd_ac97_mixer()`, then power/quirk handling. The code is framework-style rather than per-device logic, so many “odd” branches are codec workarounds rather than normal flow.
