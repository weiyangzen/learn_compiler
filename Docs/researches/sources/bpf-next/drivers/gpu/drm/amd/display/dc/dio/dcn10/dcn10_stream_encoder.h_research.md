# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn10/dcn10_stream_encoder.h

Source group: `group-001395-59d8b5212605`
Grouped report: `Docs/researches/groups/group-001395-59d8b5212605_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dio/dcn10/dcn10_stream_encoder.h`
- Purpose: Declares DCN10 stream encoder register maps, field metadata, and exported helpers.
- Important symbols: `SE_COMMON_DCN_REG_LIST`, `struct dcn10_stream_enc_registers`, `SE_COMMON_MASK_SH_LIST_*`, layered field-list macros (`SE_REG_FIELD_LIST_DCN1_0`, `...DCN2_0`, `...DCN3_0`, etc.), `struct dcn10_stream_encoder`, and the public APIs for packet/audio/blanking helpers.
- Dependencies/integration: Serves as the shared register contract for DCN10 and later stream encoder implementations such as DCN20.
- Risks/study notes: The header is broad because later generations reuse the same base structs. The field lists reveal which later features were bolted onto the same shift/mask struct rather than isolated in separate types.
