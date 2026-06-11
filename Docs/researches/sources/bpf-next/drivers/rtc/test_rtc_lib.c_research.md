# Research: sources/bpf-next/drivers/rtc/test_rtc_lib.c

Source group: `group-003150-a71d1fc96f3d`
Grouped report: `Docs/researches/groups/group-003150-a71d1fc96f3d_research.md`

## `sources/bpf-next/drivers/rtc/test_rtc_lib.c`
Purpose: KUnit coverage for `rtc_time64_to_tm()` over long date ranges.

Important symbols/configuration:
- `advance_date()` increments a civil date using `rtc_month_days()`.
- `rtc_time64_to_tm_test_date_range()` validates daily conversions over a configurable year span starting at 1900-01-01 plus a fixed `01:02:03` offset.
- Two suites: 1,000-year normal test and 160,000-year slow test.

Dependencies:
- KUnit framework and RTC library helpers/macros like `RTC_TIMESTAMP_BEGIN_1900`.

Integration role:
- Regression test for the RTC library’s Gregorian date conversion, not for any hardware driver.
- Useful for catching leap-year and weekday rollover issues.

Risks:
- Very large-range test is slow by design.
- Coverage is one-directional; it tests `rtc_time64_to_tm()`, not inverse round-tripping.

Study notes:
- `yday` is tracked as 1-based in the helper and compared directly with `tm_yday`, so this test encodes the library’s expected convention for the converted result.
