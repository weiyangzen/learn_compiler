# Research: sources/babeltrace/src/compat/utc.h

Source group: `group-000011-149f36b0923d`
Grouped report: `Docs/researches/groups/group-000011-149f36b0923d_research.md`

## `sources/babeltrace/src/compat/utc.h`
- Purpose: portable `timegm()` wrapper, with native, MinGW, and manual fallback implementations.
- Important symbols/configuration: `bt_timegm()` forwards to `timegm` or `_mkgmtime` when available; fallback computes seconds since Unix epoch manually and includes `bt_leapyear()`.
- Dependencies/integration: used wherever UTC `struct tm` to epoch conversion is needed without local-time interpretation.
- Risks: fallback explicitly does not normalize `struct tm` fields or populate weekday/year-day; overflow checking is minimal and only rejects obviously invalid field ranges.
- Study notes: manual implementation is deterministic and timezone-independent, but narrower than full libc `timegm()` behavior.
