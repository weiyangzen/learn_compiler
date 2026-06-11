# Research: sources/bpf-next/drivers/iio/test/Kconfig

Source group: `group-001963-f18c9b00a2b0`
Grouped report: `Docs/researches/groups/group-001963-f18c9b00a2b0_research.md`

## `sources/bpf-next/drivers/iio/test/Kconfig`
- **Purpose:** Kconfig entries for standalone IIO KUnit tests.
- **Key symbols/config:** `IIO_GTS_KUNIT_TEST`, `IIO_RESCALE_KUNIT_TEST`, `IIO_FORMAT_KUNIT_TEST`, `IIO_MULTIPLY_KUNIT_TEST`; all default to `KUNIT_ALL_TESTS`, with helper-specific dependencies/selects.
- **Dependencies:** `KUNIT`, plus `IIO_RESCALE` or `IIO_GTS_HELPER` where needed.
- **Integration role:** Controls whether each test object in `drivers/iio/test/` is built as builtin/module under KUnit.
- **Risks / study notes:** Comments ask for alphabetical order, but the visible entry order does not strictly follow that; maintenance drift is already present.
