# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn31/dcn31_hubbub.h

Source group: `group-001423-680a923c5e7c`
Grouped report: `Docs/researches/groups/group-001423-680a923c5e7c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn31/dcn31_hubbub.h`
- Purpose: DCN31 declaration header for extra registers, field mappings, and constructor/init APIs.
- Important symbols/configuration: `HUBBUB_REG_LIST_DCN31` extends DCN30 with HVM, DET, COMPBUF, SDPIF, clock control, mem power, and Z8 watermark registers. `HUBBUB_MASK_SH_LIST_DCN31` maps all fields needed by the DCN31 implementation, including `DET*_SIZE(_CURRENT)`, `COMPBUF_SIZE(_CURRENT)`, `CONFIG_ERROR`, `SDPIF_PORT_CONTROL`, and Z8 stutter fields.
- Dependencies: includes `dcn21/dcn21_hubbub.h`, but the macros explicitly build on DCN30 register conventions.
- Integration role: supplies the register descriptors consumed by `hubbub31_construct()` and later DCN31-derived variants.
- Risks/study notes: this header shows DCN31’s broadened control surface: CRB partitioning, host VM, VM faults, and Z8 stutter are all first-class register groups.
