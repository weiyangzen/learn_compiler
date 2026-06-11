# Research: sources/babeltrace/src/cpp-common/vendor/fmt/chrono.h

Source group: `group-000015-fe203a7ae47d`
Grouped report: `Docs/researches/groups/group-000015-fe203a7ae47d_research.md`

## `sources/babeltrace/src/cpp-common/vendor/fmt/chrono.h`
Purpose: adds fmt formatting support for chrono durations, `std::tm`, and date/time-like types.

Important symbols/configuration: `FMT_SAFE_DURATION_CAST` defaults on; provides safe conversion helpers, `gmtime()` wrapper, chrono format parsing (`parse_chrono_format`), `tm_writer`, `duration_formatter`, and `formatter<>` specializations for `std::chrono::duration`, `std::tm`, `sys_time`, `utc_time`, `local_time`, and fallback `weekday/day/month/year/year_month_day` types.

Dependencies: `<chrono>`, `<ctime>`, `<locale>`, `<ostream>`, other fmt core facilities from `format.h`.

Integration role: extends the project’s vendored fmt stack so Babeltrace code can format timestamps, durations, and calendar-like objects with fmt syntax instead of bespoke printers.

Risks: behavior depends on locale support, platform `gmtime_r/gmtime_s` availability, and chrono library feature macros. Time-zone handling is partial for some fallback paths, and some format combinations intentionally throw `format_error` (`no timezone`, `no date`, invalid precision/specifiers). Safe conversion guards add correctness but also more branches and exception paths.

Study notes: the file is mostly formatter machinery; the key operational pieces are the chrono-spec parser, `tm_writer` for actual emission, and the duration/unit formatting logic that decides between raw value formatting and `%`-style chrono formatting.
