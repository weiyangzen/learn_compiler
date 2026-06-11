# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-ilitek-ili9806e-core.h

Source group: `group-001760-bef327741dfd`
Grouped report: `Docs/researches/groups/group-001760-bef327741dfd_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-ilitek-ili9806e-core.h`
- Purpose: public internal header exposing the ILI9806E core API to the DSI and SPI frontend drivers.
- Important symbols: transport accessor `ili9806e_get_transport()`, power helpers, probe/remove helpers.
- Dependencies: relies on forward visibility of `struct drm_panel` and `struct device` from includers.
- Integration role: thin boundary between `panel-ilitek-ili9806e-core.c` and transport-specific implementations.
- Risks: no struct definitions are exposed, so all state sharing must go through `void *transport` and the helper functions.
- Study notes: the header intentionally keeps the core opaque; frontend drivers store their own descriptor/state and recover it through `ili9806e_get_transport()`.
