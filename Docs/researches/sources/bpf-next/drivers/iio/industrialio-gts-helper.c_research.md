# Research: sources/bpf-next/drivers/iio/industrialio-gts-helper.c

Source group: `group-001951-b8ccde65f92a`
Grouped report: `Docs/researches/groups/group-001951-b8ccde65f92a_research.md`

## `sources/bpf-next/drivers/iio/industrialio-gts-helper.c`
- Purpose: helper library for light-sensor style gain/time/scale conversions, plus generation of `read_avail` tables for scales and integration times.
- Important symbols: `struct iio_gts` workflows via `devm_iio_init_iio_gts()`, conversion/query helpers such as `iio_gts_total_gain_to_scale()`, `iio_gts_all_avail_scales()`, `iio_gts_avail_scales_for_time()`, `iio_gts_find_gain_time_sel_for_scale()`, and gain compensation helpers when integration time changes.
- Dependencies/configuration: relies on `iio_gain_sel_pair`, `iio_itime_sel_mul`, nano/micro fixed-point conventions, `sort()`, overflow helpers, and devm cleanup.
- Integration role: reusable math/lookup layer for drivers that expose scale and integration time in standard IIO format without duplicating table generation and selector mapping logic.
- Risks: strict sanity checks reject non-positive selectors/gains/multipliers and multiplication overflow; several helpers require exact divisibility of total gain fractions and return `-EINVAL` otherwise; “best possible” gain helpers may return non-exact fallback semantics that callers must interpret correctly.
- Study notes: the availability-table build has two products: per-time scale tables and one merged unique sorted scale table. Time-table preference order matters because some search helpers iterate `itime_table` in the provided order.
