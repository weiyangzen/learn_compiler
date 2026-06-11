# Research: sources/bpf-next/drivers/gpu/drm/tests/drm_dp_mst_helper_test.c

Source group: `group-001812-a79828006737`
Grouped report: `Docs/researches/groups/group-001812-a79828006737_research.md`

## `sources/bpf-next/drivers/gpu/drm/tests/drm_dp_mst_helper_test.c`
- Purpose: tests DP MST helper math and sideband request encode/decode fidelity.
- Important symbols:
  - `drm_dp_mst_calc_pbn_mode_cases` and `drm_dp_mst_calc_pbn_div_dp1_4_cases` define expected payload bandwidth numbers.
  - `fp_init()` builds `fixed20_12` expectations for `drm_dp_get_vc_payload_bw()`.
  - `drm_dp_mst_sideband_msg_req_cases` exercises many request-union variants.
  - `sideband_msg_req_equal()` manually compares decoded requests for union members containing pointers.
- Dependencies/config:
  - Uses `drm_dp_mst_helper.h`, DRM printer support, and an internal MST topology header.
  - Alloc/free paths for decoded sideband payloads are explicit in the test.
- Integration role:
  - Guards low-level MST bandwidth arithmetic and the ABI-like sideband request serialization used between source and branch devices.
  - The printer hook `drm_test_dp_mst_msg_printf()` makes encode/decode mismatches debuggable in KUnit logs.
- Risks/gaps:
  - The `dsc` field in `drm_dp_mst_calc_pbn_mode_test` is descriptive only; it is not consumed by the actual test call, so case naming can drift from what is really exercised.
  - Only request-body encode/decode is covered; replies, malformed packets, and topology-manager flows are not.
  - Equality relies on `memcmp` for most union layouts, which is fine here but sensitive to padding if structures change.
- Study notes:
  - Good reference for which sideband request fields require heap cleanup after decode.
  - The fixed-point bandwidth expectations are directly annotated with spec-derived formulas.
