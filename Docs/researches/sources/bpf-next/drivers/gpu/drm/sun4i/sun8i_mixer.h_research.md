# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_mixer.h

Source group: `group-001807-f5c6b01db87b`
Grouped report: `Docs/researches/groups/group-001807-f5c6b01db87b_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_mixer.h`
Purpose: mixer register definitions, format IDs, layer/mixer configuration structs, and cast/base helpers for DE2/DE3/DE33. It documents the hardware model: blender, channels, global control, sub-engine enables, channel mapping, and per-generation register layout differences.
Integration/study notes: `sun8i_layer_cfg` and `sun8i_mixer_cfg` are the main configuration ABI passed into layer init and mixer bind; the helper inlines (`sun8i_blender_base`, `sun8i_blender_regmap`, `sun8i_channel_base`) explain how the same higher-level code spans three hardware families.
