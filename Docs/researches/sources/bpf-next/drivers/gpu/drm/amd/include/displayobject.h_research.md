# Research: sources/bpf-next/drivers/gpu/drm/amd/include/displayobject.h

Source group: `group-001573-5025941a3a36`
Grouped report: `Docs/researches/groups/group-001573-5025941a3a36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/displayobject.h`
- Purpose: shared object-ID encoding for display BIOS/driver interoperability on SoC15 products. It turns display object type, object ID, and enum slot into stable 16-bit composite values.
- Important symbols/configuration: enums `display_object_type`, `encoder_object_type`, `connector_object_type`, `object_enum_id`, `object_id_bit`, plus composite enums `gpu_objet_def`, `encoder_objet_def`, `connector_objet_def`. Masks/shifts are `OBJECT_ID_MASK`, `ENUM_ID_MASK`, `OBJECT_TYPE_MASK` with shifts `0/8/12`.
- Dependencies/integration: no includes; intended for shared use with BIOS tables and display firmware-facing code. `#pragma pack(1)` is only enabled for `_X86_`, though this file mostly contains enums rather than packed structs.
- Risks: typos in public names (`gpu_objet_def`, `encoder_objet_def`, `displayobjectsoc15.h` in comments) indicate long-lived legacy naming. Because IDs are hard-coded composite constants, any consumer that reconstructs/deconstructs them must respect the exact bit layout. The connector and encoder enum spaces are narrow and fixed.
- Study notes: the core mental model is “type in bits 15:12, enum instance in 11:8, object ID in 7:0.” `CONNECTOR_OPM_ENUM_ID1..6` shows the pattern clearly and hints that OPM is reused to represent MXM lanes.
