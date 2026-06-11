# Research: sources/bpf-next/drivers/gpu/drm/vc4/tests/vc4_test_pv_muxing.c

Source group: `group-001818-7021af5fd27a`
Grouped report: `Docs/researches/groups/group-001818-7021af5fd27a_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/tests/vc4_test_pv_muxing.c`
- Purpose: KUnit coverage for VC4/VC5 pixel-valve to HVS FIFO channel assignment rules, invalid combinations, and specific regression scenarios.
- Important symbols: helpers `check_fifo_conflict`, `check_*_encoder_constraints`, `get_vc4_crtc_state_for_encoder`, `check_channel_for_encoder`; parameter descriptors/macros `PV_MUXING_TEST`, `VC4_PV_MUXING_TEST`, `VC5_PV_MUXING_TEST`; test cases `drm_vc4_test_pv_muxing`, `drm_vc4_test_pv_muxing_invalid`, and VC5 bug regressions near file end.
- Dependencies/configuration: depends on mock-device infrastructure, core VC4 HVS/CRTC state accessors like `vc4_hvs_get_new_global_state`, and KUnit parameter generation macros.
- Integration role: validates the atomic routing policy used by the real driver, especially constraints on how many outputs can be active and which channel each encoder type may occupy.
- Risks: tests encode large hand-maintained valid/invalid combination tables; if routing policy intentionally changes, the parameter sets will need broad updates.
- Study notes: regression tests specifically target prior bugs around subsequent CRTC enable, stable FIFO assignment when disabling a lower-index channel, and avoiding unrelated CRTC state pull-in.
