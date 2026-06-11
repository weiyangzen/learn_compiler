# Research: sources/bpf-next/drivers/iio/test/iio-test-format.c

Source group: `group-001963-f18c9b00a2b0`
Grouped report: `Docs/researches/groups/group-001963-f18c9b00a2b0_research.md`

## `sources/bpf-next/drivers/iio/test/iio-test-format.c`
- **Purpose:** KUnit coverage for `iio_format_value()`.
- **Key symbols:** `IIO_TEST_FORMAT_EXPECT_EQ` checks both returned length and rendered string; tests cover `IIO_VAL_INT`, fixed-point micro/nano/dB, fractional, fractional-log2, multiple values, and 64-bit integer formatting.
- **Dependencies:** KUnit, `linux/iio/iio.h`.
- **Integration role:** Verifies IIO sysfs formatting semantics that many sensor drivers rely on indirectly.
- **Risks / study notes:** Coverage is output-oriented only; there are no invalid-input/error-path tests. The cases are a good compact catalog of expected text formatting for every common `IIO_VAL_*` flavor.
