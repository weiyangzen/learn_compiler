# Research: sources/bpf-next/include/drm/drm_edid.h

Source group: `group-003717-480b1d7f2eb7`
Grouped report: `Docs/researches/groups/group-003717-480b1d7f2eb7_research.md`

## `sources/bpf-next/include/drm/drm_edid.h`
Defines raw EDID layout structs, many EDID/CEA/HDMI bitfield constants, EDID matching helpers, and both legacy `struct edid *` and newer opaque `struct drm_edid *` APIs. Key areas are the packed data structures (`edid`, `detailed_timing`, monitor range/color point blocks), panel-ID encode/decode helpers, mode extraction, infoframe generation, DDC read helpers, connector update/mode-add APIs, and quirk handling. Dependencies include connectors/devices/display modes, HDMI infoframes, I2C, and printer/debug output. This header is the sink-capability boundary for the display stack; risks are byte-order/packing correctness, dual old/new EDID APIs, and the large number of flags whose semantics come from external EDID/CTA standards.
