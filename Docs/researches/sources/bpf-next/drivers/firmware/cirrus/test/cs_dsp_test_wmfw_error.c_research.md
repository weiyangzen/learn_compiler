# Research: sources/bpf-next/drivers/firmware/cirrus/test/cs_dsp_test_wmfw_error.c

Source group: `group-001294-dfd324843c2f`
Grouped report: `Docs/researches/groups/group-001294-dfd324843c2f_research.md`

## `sources/bpf-next/drivers/firmware/cirrus/test/cs_dsp_test_wmfw_error.c`
- Purpose: KUnit negative-path coverage for WMFW parsing and algorithm/control metadata decoding, validating that malformed firmware is rejected safely.
- Important symbols:
  - `struct cs_dsp_wmfw_test_param { block_type; }` drives block-header truncation and bogus-payload tests across valid and invalid block kinds.
  - `wmfw_err_*` tests mutate WMFW header fields (`magic`, `len`, `core`) to check parser rejection.
  - `wmfw_too_short_for_*` and `wmfw_block_payload_len_garbage()` exercise structural truncation and overflow handling at block and algorithm-info boundaries.
  - Version-specific metadata corruption tests split V1 fixed-layout parsing (`wmfw_v1_*`) from V2+ variable-length string/block parsing (`wmfw_v2_*`).
- Dependencies/configuration:
  - Reuses Cirrus mock WMFW builder and mock XM header, but unlike the success tests it preloads XM directly into regmap via `cs_dsp_mock_xm_header_write_to_regmap()` so malformed files need not contain a valid XM block.
  - Suppresses parser log noise via `kunit_activate_static_stub(test, cs_dsp_can_emit_message, ...)`.
  - Separate case tables `cs_dsp_wmfw_err_test_cases_v0/v1/v2/v3` map parser expectations to WMFW format generations and HALO vs ADSP2 block types.
- Integration role: This file hardens the firmware ingestion boundary. It tests that `cs_dsp_power_up()` fails before unsafe reads, bogus string walks, or structurally inconsistent coefficient parsing can occur.
- Risks / edge cases covered:
  - Direct in-place mutation of the synthesized firmware buffer probes integer overflow, header truncation, bogus length fields, unsupported core types, and malformed metadata strings.
  - Several tests specifically target FORTIFY-sensitive cases: unterminated V1 alg/coeff names must not cause over-read via unchecked `strlen`.
  - Unknown blocks are expected to be skipped, not fatal; malformed known blocks are expected to fail with `-EOVERFLOW` or another negative status.
- Study notes:
  - The file distinguishes “unknown but ignorable” from “known but structurally invalid,” which is a key parser behavior boundary.
  - V2+ metadata parsing is length-prefixed and alignment-sensitive; the tests manipulate raw `__le32` fields to ensure block-contained string lengths never exceed the enclosing region.
  - There is visible duplication in some case tables (`wmfw_too_short_for_block_header` repeated where payload/garbage variants likely intended); that affects test breadth more than parser behavior.
