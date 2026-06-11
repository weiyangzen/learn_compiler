# Research: sources/bpf-next/include/drm/display/drm_hdcp.h

Source group: `group-003715-d7326e44f6c5`
Grouped report: `Docs/researches/groups/group-003715-d7326e44f6c5_research.md`

## `sources/bpf-next/include/drm/display/drm_hdcp.h`
- Purpose: shared HDCP 1.4/2.2 constants, register offsets, message layouts, timing values, and utility macros across HDMI/DVI/DP implementations.
- Important symbols: protocol lengths and masks, DDC register offsets, full set of HDCP2.2 message IDs and packed structs (`hdcp2_ake_*`, `hdcp2_lc_*`, `hdcp2_ske_*`, repeater messages), timeout constants, SRM-related constants, and 24-bit endian conversion helpers.
- Dependencies/integration: only uses Linux integer/endian types, so it acts as a transport-neutral protocol description used by DRM connector/bridge implementations and helper code.
- Risks: all packed structs are wire format; message size, timeout, and endianness errors will break authentication. Some macros decode status bytes bit-by-bit, so incorrect byte ordering from transport layers is a common failure mode.
- Study notes: split study between HDCP1.x DDC register model and HDCP2.2 message model; the latter is much more structured and message-driven.
