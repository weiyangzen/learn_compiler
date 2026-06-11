# Research: sources/bpf-next/drivers/media/radio/radio-ma901.c

Source group: `group-002227-230147aa7b5c`
Grouped report: `Docs/researches/groups/group-002227-230147aa7b5c_research.md`

## `sources/bpf-next/drivers/media/radio/radio-ma901.c`
- Purpose: USB FM receiver driver for MasterKit MA901, handling frequency, volume, and mono/stereo mode, with comments noting missing telemetry and mute emulation.
- Important symbols/deps: `struct ma901radio_device`, vendor command numbers `MA901_RADIO_SET_*`, setters `ma901radio_set_freq()`, `ma901radio_set_volume()`, `ma901_set_stereo()`, tuner ioctls, one volume control, simple USB lifecycle.
- Integration/risk/study notes: the device appears to retain state on its own, so probe does little initialization; the driver relies on product/manufacturer string matching because the USB ID is generic. Risks are incomplete feature coverage (`muted` field unused in control path, TODOs for stats/mute), and optimistic suspend/resume no-ops.
