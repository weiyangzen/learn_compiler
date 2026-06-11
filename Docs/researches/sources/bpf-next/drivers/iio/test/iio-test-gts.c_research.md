# Research: sources/bpf-next/drivers/iio/test/iio-test-gts.c

Source group: `group-001963-f18c9b00a2b0`
Grouped report: `Docs/researches/groups/group-001963-f18c9b00a2b0_research.md`

## `sources/bpf-next/drivers/iio/test/iio-test-gts.c`
- **Purpose:** KUnit tests for gain-time-scale helper APIs in `iio-gts-helper`.
- **Key symbols:** Unsorted `gts_test_gains`/`gts_test_itimes` intentionally exercise helper-side sorting; tests cover initialization validation, gain selection from scale/time, recomputing gain across integration-time changes, closest-gain lookup, total-gain-to-scale conversion, and availability tables.
- **Dependencies:** KUnit device helpers, `linux/iio/iio-gts-helper.h`.
- **Integration role:** Protects helper logic used by light-sensor drivers that expose scale as combined hardware gain × integration time.
- **Risks / study notes:** Static global `gts` is reused across cases, so tests rely on helper init fully reinitializing state. Invalid-table tests are useful because the helper rejects negative entries and 32-bit product overflow.
