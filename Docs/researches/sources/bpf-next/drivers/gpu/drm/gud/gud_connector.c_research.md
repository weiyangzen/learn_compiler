# Research: sources/bpf-next/drivers/gpu/drm/gud/gud_connector.c

Source group: `group-001643-37644019d1ee`
Grouped report: `Docs/researches/groups/group-001643-37644019d1ee_research.md`

## `sources/bpf-next/drivers/gpu/drm/gud/gud_connector.c`
- Purpose: connector-side implementation for GUD USB displays: detect, EDID/mode enumeration, TV/backlight property modeling, state reset, and connector/encoder object creation.
- Important symbols: `struct gud_connector`, backlight worker path, `gud_connector_detect()`, `gud_connector_get_modes()`, `gud_connector_add_properties()`, `gud_connector_fill_properties()`, and `gud_get_connectors()`.
- Dependencies: DRM atomic/connector/EDID/property helpers, Linux backlight and workqueues, GUD protocol requests via `gud_usb_get()/set()`, and UAPI constants from `<drm/gud.h>`.
- Integration role: maps device-advertised connector descriptors and property lists into DRM connector objects, while translating DRM TV/backlight state back into protocol property arrays for state validation/commit.
- Risks: EDID handling distinguishes “override” versus fallback mode lists in a subtle way; property support is protocol-driven and silently ignores unknown future properties; backlight updates require worker indirection to avoid lock ordering problems.
- Study notes: the most important local abstraction is that connector TV state doubles as the container for USB gadget properties, including backlight brightness.
