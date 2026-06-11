# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn32/dcn32_dccg.h

Source group: `group-001389-47103085d896`
Grouped report: `Docs/researches/groups/group-001389-47103085d896_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn32/dcn32_dccg.h`
- Purpose: DCN3.2 register/mask metadata for the implementation above.
- Important symbols: `DCCG_MASK_SH_LIST_DCN32(mask_sh)` defines field mappings for per-DPP DTO, per-DPSTREAM source/enables, OTG pixel-rate-div, DTBCLK_P source, and dentist resync fields.
- Dependencies: includes `dcn31/dcn31_dccg.h`; the macros assume the generated register naming convention used by the shared register helpers.
- Integration role: enables the DCN3.2 code to operate with the same `struct dcn_dccg` register/mask abstraction used across display generations.
- Risks: like DCN3.14, this macro list repeats `OTG3_PIXEL_RATE_DIVK2`; any mismatch between these field names and the hardware headers will surface only at runtime. There is no separate register-list macro here, so it relies on inherited register coverage elsewhere.
- Study notes: the presence of `DENTIST_DISPCLK_CHG_DONE`, `RDIVIDER`, and `WDIVIDER` fields explains the dedicated FIFO-resync helper in the `.c` file.
