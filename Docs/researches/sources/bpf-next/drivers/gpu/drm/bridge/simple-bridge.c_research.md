# Research: sources/bpf-next/drivers/gpu/drm/bridge/simple-bridge.c

Source group: `group-001619-5123573a3aed`
Grouped report: `Docs/researches/groups/group-001619-5123573a3aed_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/simple-bridge.c`
Purpose: minimal DRM bridge driver for “dumb” external bridges/DACs that mostly need power sequencing plus connector exposure. It wraps a downstream `next_bridge`, optionally exposes a connector, and optionally supplies timing metadata for specific chips.

Important symbols/configuration:
- `struct simple_bridge_info`: per-compatible static data, especially `timings` and DRM `connector_type`.
- `struct simple_bridge`: owns `drm_bridge`, `drm_connector`, optional `vdd` regulator, optional `enable` GPIO.
- `simple_bridge_get_modes()`: prefers downstream bridge EDID via `DRM_BRIDGE_OP_EDID`; otherwise falls back to no-EDID modes up to 1920x1200 with preferred 1024x768.
- `simple_bridge_attach()`: always attaches the downstream bridge, then creates a connector unless `DRM_BRIDGE_ATTACH_NO_CONNECTOR` was requested.
- `simple_bridge_probe()`: finds downstream bridge from OF graph port 1, acquires optional power resources, publishes bridge timings from OF match data.

Dependencies/integration:
- Linux platform driver + OF graph discovery.
- DRM bridge/connector/EDID helpers.
- Integrates as a pass-through bridge in a larger display pipeline; downstream bridge presence is mandatory.

Risks:
- `simple_bridge_connector_detect()` and EDID paths assume `next_bridge` exists and supports requested ops as expected.
- Power sequencing is very simple: regulator enable then GPIO high, reverse on disable; no chip-specific delays.
- Several compatibles only provide connector type, so electrical timing correctness depends on downstream/display side.

Study notes:
- This file is mostly infrastructure glue plus OF match table.
- The OF match data documents supported bridge/DAC identities and whether custom `drm_bridge_timings` are needed.
