# Research: sources/bpf-next/sound/core/seq_device.c

Source group: `group-004211-55e3e133a505`
Grouped report: `Docs/researches/groups/group-004211-55e3e133a505_research.md`

## `sources/bpf-next/sound/core/seq_device.c`
- Purpose: ALSA sequencer device bus/driver framework that decouples card drivers from sequencer-specific drivers and supports module autoloading.
- Important symbols: `snd_seq_bus_type`, bus `match/probe/remove`, `snd_seq_device_new()`, `__snd_seq_driver_register()`, `snd_seq_driver_unregister()`, autoload helpers/work item, and `snd_seq_device_load_drivers()`.
- Dependencies: Linux device model, ALSA card/device management, sequencer driver/device types, optional procfs support, and `request_module()`.
- Integration role: card-side code registers a `snd_seq_device`; matching sequencer drivers bind later via bus matching on `id` and `argsize`, optionally through deferred module autoload.
- Risks/study notes: autoload is globally gated by `snd_seq_in_init`; matching is strict on both ID string and `argsize`, which is part of the ABI contract for a sequencer device type.
