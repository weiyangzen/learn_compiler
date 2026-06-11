# Research: sources/bpf-next/drivers/gpu/drm/sun4i/sunxi_engine.h

Source group: `group-001808-1d45dafe31c4`
Grouped report: `Docs/researches/groups/group-001808-1d45dafe31c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/sun4i/sunxi_engine.h`
Purpose: common abstraction for sunXi display engines.

- Important symbols: `struct sunxi_engine_ops` callback set for atomic begin/check, commit, layer creation, color correction, vblank quirk, and mode set; `struct sunxi_engine` carrying ops, OF node, regmap, ID, and list linkage; inline wrappers dispatch optional ops safely.
- Dependencies: forward-declared DRM types, regmap/device-tree ownership outside this header.
- Integration role: lets common sun4i DRM code drive multiple engine implementations through a uniform interface.
- Risks/study notes: `layers_init` is documented as mandatory and wrappers return `-ENOSYS` if absent; most other callbacks are optional, so behavior depends heavily on per-engine implementations not shown here.
