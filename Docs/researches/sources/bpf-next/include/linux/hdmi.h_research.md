# Research: sources/bpf-next/include/linux/hdmi.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/hdmi.h`
- Purpose: HDMI/DP infoframe and packet definition header plus pack/check/unpack APIs.
- Important symbols/config: packet/infoframe type enums, OUI constants, size macros, enums for colorspace/aspect/colorimetry/audio/HDR/3D/content metadata, structs for AVI/DRM/SPD/audio/vendor infoframes, HDR sink metadata, union `hdmi_infoframe`, and pack/check helpers for each frame type plus generic pack/unpack/log functions.
- Dependencies/integration: used by display drivers to build or parse HDMI infoframes and DP audio SDP payloads.
- Risks: on-wire packing sizes and enum meanings are protocol ABI; several APIs distinguish `pack()` vs `pack_only()` and include validation helpers, suggesting callers should validate before emitting.
- Study notes: the header spans both HDMI-specific infoframes and a DP-specific audio packing helper, reflecting shared infoframe payload logic across display transports.
