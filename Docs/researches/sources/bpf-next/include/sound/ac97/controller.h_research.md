# Research: sources/bpf-next/include/sound/ac97/controller.h

Source group: `group-003849-07ee5c21b9c5`
Grouped report: `Docs/researches/groups/group-003849-07ee5c21b9c5_research.md`

## `sources/bpf-next/include/sound/ac97/controller.h`
Defines the kernel-side AC97 bus controller abstraction used to register a physical AC-Link controller with the AC97 bus layer. Key symbols are `struct ac97_controller`, `struct ac97_controller_ops`, `AC97_BUS_MAX_CODECS`, and the `snd_ac97_controller_register()/unregister()` API gated by `CONFIG_AC97_BUS_NEW`; dependencies are Linux device/list infrastructure plus `struct ac97_codec_device` consumers elsewhere, and the main risk is that controllers must provide correct reset/read/write callbacks and slot masks because the fallback stub returns `ERR_PTR(-ENODEV)` when the bus feature is disabled.
