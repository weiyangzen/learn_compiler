# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn31/dcn31_afmt.h

Source group: `group-001395-59d8b5212605`
Grouped report: `Docs/researches/groups/group-001395-59d8b5212605_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dcn31/dcn31_afmt.h`
- Purpose: Declares DCN31 AFMT register metadata and object layout.
- Important symbols: `AFMT_DCN31_REG_LIST` adds `AFMT_MEM_PWR`; `DCN31_AFMT_MASK_SH_LIST` adds memory power fields along with audio info/channel/status fields; `struct dcn31_afmt`.
- Dependencies/integration: Supplies the register/field contract used by `dcn31_afmt.c`; relies on generic `struct afmt`.
- Risks/study notes: Low-power support here is an incremental extension over prior AFMT generations; mismatched field definitions would break both reused audio setup helpers and local power control.
