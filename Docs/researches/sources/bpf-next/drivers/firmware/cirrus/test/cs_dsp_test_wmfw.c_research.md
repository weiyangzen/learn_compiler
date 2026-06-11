# Research: sources/bpf-next/drivers/firmware/cirrus/test/cs_dsp_test_wmfw.c

Source group: `group-001294-dfd324843c2f`
Grouped report: `Docs/researches/groups/group-001294-dfd324843c2f_research.md`

## `sources/bpf-next/drivers/firmware/cirrus/test/cs_dsp_test_wmfw.c`
- Purpose: KUnit validation of successful WMFW image loading paths, focusing on how firmware payload blocks are translated into register writes for ADSP2 and HALO memory layouts.
- Important symbols:
  - `struct cs_dsp_wmfw_test_param { num_blocks, mem_type }` parameterizes payload size and target memory region.
  - `wmfw_write_*` test families cover single payloads, multiple adjacent payloads, reverse-ordered payload definitions, sparse unordered blocks, whole-PM downloads, mixed packed/unpacked regions, and embedded info blocks.
  - Packed/unpacked boundary tests such as `wmfw_write_packed_*_trailing` and `wmfw_write_packed_*_leading` specifically verify HALO XY packing behavior around alignment boundaries.
  - `cs_dsp_wmfw_test_common_init()` sets up mock regmap, XM header, WMFW builder, and stubs `cs_dsp_can_emit_message()` to suppress noisy logging.
- Dependencies/configuration:
  - Includes internal `../cs_dsp.h`, implying some tests depend on non-exported parser/loader details in addition to public headers.
  - Uses `cs_dsp_mock_reg_block_length_*`, `cs_dsp_mock_base_addr_for_mem()`, and memory-region constants like `WMFW_HALO_PM_PACKED`, `WMFW_ADSP2_XM`, `WMFW_ADSP2_PM`.
  - Defines separate suites for HALO WMFW v3 and ADSP2 WMFW v0/v1/v2 in both 16-bit and 32-bit modes.
- Integration role: This is the positive-path loader verification layer for `cs_dsp_power_up()`, ensuring the firmware parser writes the correct bytes to the correct register-address spaces for each DSP family/format variant.
- Risks / edge cases covered:
  - Payload size normalization loops ensure test payloads land on valid 4-byte and register-block boundaries; this mirrors loader constraints and prevents false negatives.
  - HALO packed/unpacked mixed cases are the highest-value ABI-sensitive tests here because they validate address math across two register encodings.
  - `wmfw_load_with_info()` verifies that informational blocks are tolerated and do not perturb subsequent data block handling.
- Study notes:
  - The recurring pattern “write payload, `cs_dsp_power_up`, raw-read regmap, drop expected bytes, assert cache clean” is the fundamental verification idiom.
  - For XM tests, offsets are adjusted to avoid overwriting the mandatory XM header payload; that header is part of the loader contract in these tests.
  - Sparse/unordered payload tests show the loader must not assume block ordering or contiguity inside a WMFW file.
