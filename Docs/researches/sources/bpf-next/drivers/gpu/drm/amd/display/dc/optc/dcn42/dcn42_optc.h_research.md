# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn42/dcn42_optc.h

Source group: `group-001439-c1674472b379`
Grouped report: `Docs/researches/groups/group-001439-c1674472b379_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/optc/dcn42/dcn42_optc.h`
- Purpose: DCN4.2 OPTC mask schema with new CRC register layout, RSMU underflow fields, PWA frame-sync fields, and FGCG coverage.
- Important symbols: `OPTC_COMMON_MASK_SH_LIST_DCN42(mask_sh)`, `dcn42_timing_generator_init()`, `optc42_enable_pwa()`, `optc42_disable_pwa()`, `optc42_tg_init()`, `optc42_clear_optc_underflow()`, `optc42_is_optc_underflow_occurred()`.
- Dependencies: uses the same DAL field-description macros as prior generations, but adds new blocks such as `ODM0_OPTC_RSMU_UNDERFLOW` and `OTG_PWA_FRAME_SYNC_CONTROL`.
- Integration role: enables the DCN4.2 `.c` file to use separate RGB CRC registers and new PWA/RSMU controls while keeping the normal `struct optc` abstraction.
- Risks/study notes: this header is the key evidence that CRC1-specific field names exist, which makes the CRC1 read path in `dcn42_optc.c` worth a closer audit.
