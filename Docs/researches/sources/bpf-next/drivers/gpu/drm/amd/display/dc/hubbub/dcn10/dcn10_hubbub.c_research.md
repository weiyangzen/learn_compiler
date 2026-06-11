# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn10/dcn10_hubbub.c

Source group: `group-001422-d29ae37ef05f`
Grouped report: `Docs/researches/groups/group-001422-d29ae37ef05f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn10/dcn10_hubbub.c`
- Purpose: DCN1 HUBBUB implementation for watermarks, self-refresh and pstate control, DCHUB aperture programming, DCC capability calculation, soft reset, and global timer access.
- Important symbols: `hubbub1_program_*_watermarks` update four watermark sets with optional “safe_to_lower” semantics; `hubbub1_verify_allow_pstate_change_high` polls debug bits and can force pstate allow to avoid hangs; `hubbub1_get_dcc_compression_cap` derives DCC mode from pixel format, swizzle, access direction, and detile-buffer sizing.
- Dependencies: uses register helpers, `dc->debug` knobs, watermark structs, surface format/swizzle enums, and DCHUB init data.
- Integration role: base HUBBUB behavior reused conceptually by later generations, especially the watermark helpers and DCC decision logic.
- Risks/study notes: the pstate “force allow” fallback is a strong workaround that changes hardware behavior after timeout; DCC support is limited to graphics RGB formats in this subset; `dchub_initialzied` is misspelled in the struct field update but likely matches external definition.
