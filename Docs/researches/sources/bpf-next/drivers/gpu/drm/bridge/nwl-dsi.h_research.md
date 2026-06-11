# Research: sources/bpf-next/drivers/gpu/drm/bridge/nwl-dsi.h

Source group: `group-001617-f6e73038ffc3`
Grouped report: `Docs/researches/groups/group-001617-f6e73038ffc3_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/nwl-dsi.h`
- Purpose: register and bitfield definition header for `nwl-dsi.c`.
- Important symbols/config: register offsets for host, DPI, packet, and IRQ blocks; IRQ status/mask bits; packed-field helpers for TX packet control and RX packet parsing; symbolic encodings for video mode and pixel formats.
- Dependencies/integration: heavily coupled to `nwl-dsi.c`; uses `FIELD_PREP`/`FIELD_GET` and kernel bit macros.
- Risks: no abstractions beyond macros, so misuse in the C file will compile cleanly. The naming distinguishes DPI “color coding” from payload “pixel format”; that split is easy to confuse when extending the driver.
- Study notes: keep this header open while reading transfer code. `NWL_DSI_WC`, `NWL_DSI_TX_DT`, `NWL_DSI_RX_DT`, and IRQ bits are the most important macros.
