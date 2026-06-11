# Research: sources/bpf-next/drivers/iio/test/iio-test-rescale.c

Source group: `group-001963-f18c9b00a2b0`
Grouped report: `Docs/researches/groups/group-001963-f18c9b00a2b0_research.md`

## `sources/bpf-next/drivers/iio/test/iio-test-rescale.c`
- **Purpose:** Parameterized KUnit tests for `rescale_process_scale()` and `rescale_process_offset()`.
- **Key symbols:** `struct rescale_tc_data` describes each case; `KUNIT_ARRAY_PARAM` generates descriptive parameter sets; helper routines convert formatted strings back to nano-units to compare relative error.
- **Dependencies:** KUnit, `linux/iio/afe/rescale.h`, formatting/parsing helpers from IIO core.
- **Integration role:** Verifies that the rescale helper handles multiple input representation types, very small scales, sign corner cases, decimal overflow, and large-value arithmetic.
- **Risks / study notes:** Scale tests compare by reformatting to strings and parsing back, so they validate the full rescale+format pipeline rather than raw intermediate integers. Offset expectations are sometimes intentionally truncated integer strings, reflecting current helper behavior rather than exact analytic values.
