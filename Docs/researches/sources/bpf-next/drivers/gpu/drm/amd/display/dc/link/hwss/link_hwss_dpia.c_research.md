# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_dpia.c

Source group: `group-001434-2ae637f323b3`
Grouped report: `Docs/researches/groups/group-001434-2ae637f323b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_dpia.c`
- Purpose: HWSS variant for USB4 DPIA/tunneled DP links, with custom output enable/disable and MST slot synchronization through DMUB.
- Important symbols: `update_dpia_stream_allocation_table`, `enable_dpia_link_output`, `disable_dpia_link_output`, `set_dio_dpia_link_test_pattern`, and singleton `dpia_link_hwss`.
- Dependencies: combines DIO helpers with DPIA-specific encoder callbacks like `enable_dpia_output`/`disable_dpia_output`, DMUB API `dc_process_dmub_set_mst_slots`, and link-service FEC policy.
- Integration role: used for flexible DIG mapping / USB4 tunneled endpoints; it keeps most DIO behavior but swaps PHY control and payload accounting.
- Risks: lane-settings callback is a stub, so any caller expecting per-lane programming gets no-op behavior. Pre-training behavior changes based on `enable_dpia_pre_training` and `unify_link_enc_assignment`, which makes sequencing conditional.
- Study notes: unlike normal DIO, test-pattern programming only allows `DP_TEST_PATTERN_VIDEO_MODE`; non-video patterns are ignored here.
