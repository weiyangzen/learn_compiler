# Research: sources/bpf-next/drivers/gpu/drm/amd/display/include/grph_object_ctrl_defs.h

Source group: `group-001450-51a253b146ad`
Grouped report: `Docs/researches/groups/group-001450-51a253b146ad_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/grph_object_ctrl_defs.h`
Purpose: large shared schema header for BIOS/parser/ASIC-control/display-object metadata.

Important symbols/configuration: device abstractions (`dal_device_type`, `device_id`), I2C/HPD descriptors, timing structs (`device_timing`, `embedded_panel_info`), firmware/VRAM/spread-spectrum info, transmitter/channel-mapping structs, integrated BIOS info blob (`struct integrated_info`), and assorted constants for array sizes and sentinel values.

Dependencies/integration: includes `grph_object_defs.h`; many structs are clearly ABI-shaped copies of ATOM BIOS data and are likely filled by BIOS parsing code then consumed across DAL.

Risks: heavy use of bitfields and packed-like BIOS-facing layouts makes compiler/endianness assumptions important; comments indicate versioned structure growth (`V6`, `V7`, `V9`, `V11`, `V2.1`) without explicit tagging in the C type itself.

Study notes: treat this as a schema/contract header rather than logic. The nested `integrated_info` is especially important for firmware-derived platform capabilities.
