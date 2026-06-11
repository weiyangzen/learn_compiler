# Research: sources/bpf-next/sound/hda/core/ext/bus.c

Source group: `group-004226-c94e55fa80f8`
Grouped report: `Docs/researches/groups/group-004226-c94e55fa80f8_research.md`

## `sources/bpf-next/sound/hda/core/ext/bus.c`
Purpose: extended-core bus support for ASoC-style HDA devices and drivers.

Important symbols/configuration:
- `snd_hdac_ext_bus_init/exit()`.
- `snd_hdac_ext_bus_device_remove()` removes all codec devices created on the bus.
- Driver registration wrappers: `snd_hda_ext_driver_register()` / `snd_hda_ext_driver_unregister()`.

Dependencies:
- Base HDA bus type and `struct hdac_driver`.
- Uses `HDA_DEV_ASOC` as the driver/device type.

Integration role:
- Adds ext-bus metadata (`ext_ops`, `idx`, `cmd_dma_state`) and a bus-side API for registering extended codec drivers.

Risks:
- `snd_hdac_ext_bus_device_remove()` unregisters and then drops device refs for every codec still on the list; callers must ensure no parallel user holds assumptions about bus membership.
- `bus->idx` is hardcoded to `0`, with a FIXME noting no multi-bus assignment scheme.

Study notes:
- This is the extended-bus entry layer; actual link and stream mechanics live in the other `ext/` files.
