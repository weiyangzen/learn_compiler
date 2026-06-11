# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn42/dcn42_optc.c

Source group: `group-001439-c1674472b379`
Grouped report: `Docs/researches/groups/group-001439-c1674472b379_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn42/dcn42_optc.c`
- Purpose: DCN4.2 OPTC specialization with separate RGB CRC registers, PWA frame-sync control, RSMU-aware underflow handling, and customized double-buffer lock programming.
- Important symbols: `optc42_get_crc()`, `optc42_enable_pwa()`, `optc42_disable_pwa()`, `optc42_clear_optc_underflow()`, `optc42_is_optc_underflow_occurred()`, `optc42_tg_init()`, `optc42_lock_doublebuffer_enable()`, `dcn42_tg_funcs`.
- Dependencies: builds on `dcn35`, `dcn401`, `dc_dmub_srv.h`, and `dc_trace.h`; reuses many DCN4.01 and DCN3.5 helper callbacks.
- Integration role: swaps in new CRC/underflow/PWA behaviors while preserving most of the DCN4.01 control flow for DRR, ODM, update-lock waits, and out-mux control.
- Risks/study notes: `optc42_get_crc()` uses `CRC0_*` field names when reading `OTG_CRC1_DATA_*` registers in the second-engine case, which looks suspicious given the header exposes `CRC1_*`; `lock_doublebuffer_enable()` programs several hardcoded offsets (`20`, `100`, `200`) around blanking positions, so timing-window reasoning matters here.
