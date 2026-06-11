# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_hpo_dp.c

Source group: `group-001434-2ae637f323b3`
Grouped report: `Docs/researches/groups/group-001434-2ae637f323b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_hpo_dp.c`
- Purpose: HWSS implementation for HPO DP / 128b-132b style link hardware using HPO stream and link encoders instead of classic DIG/DIO blocks.
- Important symbols: `set_hpo_dp_throttled_vcp_size`, `set_hpo_dp_hblank_min_symbol_width`, HPO stream/link encoder setup helpers, and singleton `hpo_dp_link_hwss`.
- Dependencies: uses `hpo_dp_stream_encoder`, `hpo_dp_link_encoder`, DCCG clock-gating hooks, and link-service bandwidth helpers.
- Integration role: provides the alternative backend for DP2/HPO-capable paths, especially around payload throttling and HPO-specific PHY/test-pattern programming.
- Risks: fewer null checks than DIO code; many vtable calls are assumed mandatory. `set_hblank_min_symbol_width` depends on fixed-point math and current timing/link-bandwidth state.
- Study notes: compare this file to DIO HWSS to see the architectural split: HPO moves throttling and test-pattern control onto HPO-specific encoder objects.
