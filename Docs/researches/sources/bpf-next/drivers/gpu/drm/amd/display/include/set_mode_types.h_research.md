# Research: sources/bpf-next/drivers/gpu/drm/amd/display/include/set_mode_types.h

Source group: `group-001450-51a253b146ad`
Grouped report: `Docs/researches/groups/group-001450-51a253b146ad_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/set_mode_types.h`
Purpose: HDMI infoframe raw/bitfield layout types used during mode programming.

Important symbols/configuration: `enum info_frame_flag`, `struct hdmi_info_frame_header`, packed `struct info_packet_raw_data`, and `union hdmi_info_packet` exposing both raw bytes and AVI-infoframe bitfields.

Dependencies/integration: includes `dc_types.h` and `<linux/hdmi.h>`; likely used by mode-set/output-packet programming code.

Risks: heavy bitfield use plus `#pragma pack(1)` makes layout assumptions compiler-sensitive; field names mirror spec bit positions rather than semantic names, so usage is easy to misuse without the HDMI spec.

Study notes: this is a transport packet schema, not a packet builder.
