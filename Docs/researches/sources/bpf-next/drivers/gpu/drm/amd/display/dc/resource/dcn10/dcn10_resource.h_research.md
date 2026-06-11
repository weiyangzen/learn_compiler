# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn10/dcn10_resource.h

Source group: `group-001440-ae73909db134`
Grouped report: `Docs/researches/groups/group-001440-ae73909db134_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn10/dcn10_resource.h`
- Purpose: exposes the DCN1.0 resource-pool type and selected helper APIs used outside the implementation file.
- Important symbols/config: `TO_DCN10_RES_POOL` casts generic pools; `struct dcn10_resource_pool` wraps `resource_pool`; exports include `dcn10_create_resource_pool()`, `dcn10_find_first_free_match_stream_enc_for_link()`, `dcn10_get_vstartup_for_pipe()`, and `dcn10_get_default_tiling_info()`. It also exposes external DML model descriptors `dcn1_0_ip` and `dcn1_0_soc`.
- Dependencies: includes `core_types.h` and `dml/dcn10/dcn10_fpu.h`, which makes the DML coupling explicit at the header level.
- Integration role: this header surfaces both construction and a few DCN-only resource helpers needed by other parts of the display stack.
- Risks: the presence of external DML globals in the public header increases coupling between resource construction and the floating-point bandwidth model.
- Study notes: compared with DCE headers, this one signals the broader scope of DCN resource setup: more helper exports and direct linkage to the DML bandwidth model.
