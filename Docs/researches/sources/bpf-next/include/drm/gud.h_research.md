# Research: sources/bpf-next/include/drm/gud.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/drm/gud.h`
USB display-protocol ABI header for Generic USB Display devices: it defines packed, little-endian request/response structs (`gud_display_descriptor_req`, `gud_display_mode_req`, `gud_set_buffer_req`, `gud_state_req`), property IDs, pixel formats, connector/status enums, and control request numbers. It depends on kernel integer types and implicit bit macros, and integrates between DRM host code and device firmware over USB control/bulk transfers; main risks are strict wire-layout/endian requirements, flexible-array packing, `FULL_UPDATE` being incompatible with compression, and standalone include fragility because `BIT()` is used without a local bits header.
