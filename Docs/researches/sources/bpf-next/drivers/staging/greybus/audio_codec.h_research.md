# Research: sources/bpf-next/drivers/staging/greybus/audio_codec.h

Source group: `group-003316-e070d19f23f8`
Grouped report: `Docs/researches/groups/group-003316-e070d19f23f8_research.md`

## `sources/bpf-next/drivers/staging/greybus/audio_codec.h`
- Purpose: shared audio driver types and exported function prototypes.
- Important symbols: `struct gbaudio_codec_info`, `struct gbaudio_module_info`, `struct gbaudio_data_connection`, stream/module state enums, device/jack bitmasks, protocol helper prototypes.
- Dependencies/integration: central header for codec, module, topology, helper, and protocol files.
- Risks: several fixed limits and assumptions are visible here, e.g. `NAME_SIZE 32`, `MAX_DAIS 2`, and state arrays of length `2` for playback/capture only.
- Study notes: `gbaudio_module_info` is the main aggregate for topology, connections, controls, widgets, jacks, and manager registration.
