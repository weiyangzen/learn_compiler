# Research: sources/bpf-next/drivers/firmware/cirrus/test/cs_dsp_test_bin_error.c

Source group: `group-001292-d1f1119228c1`
Grouped report: `Docs/researches/groups/group-001292-d1f1119228c1_research.md`

## `sources/bpf-next/drivers/firmware/cirrus/test/cs_dsp_test_bin_error.c`
- Purpose: KUnit negative-path coverage for BIN parsing and validation in `cs_dsp_power_up()`, checking that malformed headers, truncated blocks, bogus lengths, and unsupported block types fail safely while unknown blocks are skipped.
- Test fixture: `struct cs_dsp_test_local` stores the BIN builder, XM header blob, WMFW builder, generated firmware, and WMFW version. Unlike the success tests, the XM header is injected into WMFW data so loader preconditions are satisfied while the BIN itself is perturbed.
- Important symbols: `cs_dsp_bin_err_test_mock_algs[]` provides a single dummy algorithm; `struct cs_dsp_bin_test_param` parameterizes raw block type; `bin_test_block_types_cases[]` mixes legal-looking and illegal block types including metadata/info and arbitrary numeric values.
- Main error cases: invalid magic (`bin_err_wrong_magic`), file too short for BIN header (`bin_err_too_short_for_header`), invalid header length (`bin_err_bad_header_length`), wrong `core_ver` (`bin_err_bad_core_type`), truncation before full block header/payload, and garbage `wmfw_coeff_item.len` values including large signed/unsigned edge cases.
- Positive compatibility check: `bin_load_with_unknown_blocks()` shows that unknown block types at the start of the BIN should be ignored, and a later valid YM payload must still be applied correctly. That documents tolerant forward-compatibility behavior.
- Parsing dependencies: the tests directly reinterpret firmware bytes as `struct wmfw_coeff_hdr` and `struct wmfw_coeff_item`, mutate little-endian fields with `cpu_to_le32()`/`le32_to_cpu()`, and then expect `cs_dsp_power_up()` to reject them.
- Integration role: these suites exercise BIN validation paths in the shared `cs_dsp` loader for Halo and both ADSP2 layouts, complementing the positive-path placement tests in `cs_dsp_test_bin.c`.
- Setup details: `cs_dsp_bin_err_test_common_init()` allocates a mock regmap, creates a mandatory XM header, embeds it into a dummy WMFW, initializes the DSP via `cs_dsp_adsp2_init()` or `cs_dsp_halo_init()`, and suppresses noisy driver logs with a static stub on `cs_dsp_can_emit_message()`.
- Risks/limitations visible here: tests assert only success/failure, not specific errno values or diagnostic messages; they mutate generated firmware buffers in place, so cases depend on builder output layout remaining stable; only one mock algorithm is present, so multi-algorithm error interactions are out of scope.
- Study notes: start with `bin_load_with_unknown_blocks()` and `bin_block_payload_len_garbage()` because they show the BIN layout assumptions most clearly. The common init also demonstrates the minimum WMFW/XM state needed before BIN validation can even run.
