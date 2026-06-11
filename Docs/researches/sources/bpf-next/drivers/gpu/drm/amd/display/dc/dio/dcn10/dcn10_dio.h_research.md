# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn10/dcn10_dio.h

Source group: `group-001395-59d8b5212605`
Grouped report: `Docs/researches/groups/group-001395-59d8b5212605_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn10/dcn10_dio.h`
- Purpose: Declares DCN10 DIO register layout and constructor.
- Important symbols: `DIO_REG_LIST_DCN10`, `struct dcn_dio_{registers,shift,mask}`, `struct dcn10_dio`, `TO_DCN10_DIO()`.
- Dependencies/integration: Thin adapter around generic `dio.h`.
- Risks/study notes: Only one visible register/field is modeled here, reinforcing that this object is narrowly scoped.
