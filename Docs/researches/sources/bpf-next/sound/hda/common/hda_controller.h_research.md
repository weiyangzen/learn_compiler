# Research: sources/bpf-next/sound/hda/common/hda_controller.h

Source group: `group-004225-1708fd4c377c`
Grouped report: `Docs/researches/groups/group-004225-1708fd4c377c_research.md`

## `sources/bpf-next/sound/hda/common/hda_controller.h`
Primary shared controller header describing HDA controller capabilities, stream wrappers, controller callbacks, and exported controller-side APIs.

Important symbols:
- Driver capability bitfield `AZX_DCAPS_*` controls transport, PM, MSI, stream-tag, buffer, and reset quirks.
- `struct azx_dev` wraps `struct hdac_stream` with IRQ/position flags.
- `struct hda_controller_ops` abstracts controller-specific hooks such as MSI reset, position validation, and link power control.
- `struct azx_pcm` binds ALSA `snd_pcm` instances back to controller, codec, and logical HDA PCM.
- `struct azx` is the controller object: embedded `struct hda_bus`, stream counts/indexes, callbacks, mutexes, PCM list, probe mask, feature flags, and optional saved DSP-loader stream state.

Dependencies and integration:
- Pulls in ALSA PCM/core headers and HDA codec/register definitions.
- Used pervasively by `controller.c`; codec code interacts indirectly through embedded `struct hda_bus`.

Risks and study notes:
- Capability bits are the main “configuration ABI” for controller behavior in this subset.
- `azx_bus(chip)` and `bus_to_azx()` are central conversion macros; many controller functions depend on embedded layout stability.
