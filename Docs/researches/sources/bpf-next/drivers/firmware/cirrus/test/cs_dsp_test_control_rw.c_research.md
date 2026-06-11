# Research: sources/bpf-next/drivers/firmware/cirrus/test/cs_dsp_test_control_rw.c

Source group: `group-001294-dfd324843c2f`
Grouped report: `Docs/researches/groups/group-001294-dfd324843c2f_research.md`

## `sources/bpf-next/drivers/firmware/cirrus/test/cs_dsp_test_control_rw.c`
- Purpose: KUnit coverage for `cs_dsp` coefficient control read/write semantics across DSP states, control flags, seek/length handling, and multiple DSP/fw variants.
- Important symbols:
  - `struct cs_dsp_ctl_rw_test_param` drives memory type, algorithm id, offset, byte length, and control flags.
  - `cs_dsp_ctl_rw_test_algs[]` defines mock algorithm memory layouts used to translate `(alg_id, mem_type, offs_words)` into concrete register addresses.
  - `_find_alg_entry()` and `_get_alg_mem_base_words()` are the core address-selection helpers; `_create_dummy_wmfw()` seeds a minimal firmware image with an XM header.
  - Test bodies exercise `cs_dsp_coeff_lock_and_read_ctrl()` / `cs_dsp_coeff_lock_and_write_ctrl()` under running, stopped, powered-down, wrong-firmware, cached, truncated, and out-of-bounds conditions.
- Dependencies/configuration:
  - Heavy use of Cirrus test helpers from `cs_dsp_test_utils.h`: mock regmap, mock WMFW builder, mock XM header, base-address helpers, dirty-cache inspection.
  - Uses KUnit resource cleanup via `KUNIT_DEFINE_ACTION_WRAPPER` for `put_device`, `cs_dsp_stop`, and `cs_dsp_remove`.
  - Initializes suites for `WMFW_HALO` and `WMFW_ADSP2` in 16-bit/32-bit and WMFW v1/v2/v3 combinations via `cs_dsp_*_init()` and `kunit_test_suites(...)`.
- Integration role: This file validates the public-ish control I/O contract of the Cirrus DSP firmware loader/runtime, especially the distinction between live DSP reads/writes and cached control access when firmware is not running.
- Risks / edge cases covered:
  - Volatile controls must fail when DSP is not running or the loaded/running firmware no longer matches the control’s originating image.
  - Seek and partial-length operations are expected to be DSP-word aligned; OOB seek/length combinations must not touch hardware/cache.
  - Read-only/write-only semantics are asymmetric: reads from write-only controls are explicitly allowed, writes to read-only are not.
- Study notes:
  - The parameter matrices are the real test design: `KUNIT_ARRAY_PARAM(...)` plus shared test bodies produce broad coverage without per-case duplication.
  - `flags == 0` is treated as meaningful in several scenarios, notably “volatile while firmware is running”; that behavior is encoded by the tests rather than documented here.
  - Dirty-regmap checks are used as a negative oracle: many error tests assert absence of unexpected writes, not just returned error codes.
