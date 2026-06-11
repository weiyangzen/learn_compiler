# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn401/dcn401_dccg.h

Source group: `group-001389-47103085d896`
Grouped report: `Docs/researches/groups/group-001389-47103085d896_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dccg/dcn401/dcn401_dccg.h`
- Purpose: DCN4.01 register/mask metadata and public prototypes for the new DP DTO-centric implementation.
- Important symbols: `DCCG_MASK_SH_LIST_DCN401(mask_sh)` maps DP DTO enable bits, TMDS pixel-rate-div fields, DPDTO integer fields, expanded LE gate fields, and FE/BE symclk root-gating fields; prototypes expose DP DTO, DSC DTO/ref modes, LE controls, pixel-rate-div, DTBCLK_P source, and physymclk control.
- Dependencies: includes `dcn32/dcn32_dccg.h`, so it inherits the earlier DCCG model and replaces selected semantics.
- Integration role: enables the implementation to bind DP DTO, wider LE instance coverage, and expanded root-gating bits onto the common `struct dcn_dccg` abstraction.
- Risks: the header declares `dccg401_set_src_sel()` but no visible implementation exists here. As in other headers, correctness depends on generated field names matching the actual ASIC register descriptions.
- Study notes: the mask list shows which concepts changed from DCN3.x to DCN4.x: TMDS dividers and DP DTO integers now coexist in `OTG_PIXEL_RATE_DIV`.
