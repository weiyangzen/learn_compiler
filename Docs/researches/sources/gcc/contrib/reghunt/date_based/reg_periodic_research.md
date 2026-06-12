# Research: sources/gcc/contrib/reghunt/date_based/reg_periodic

## Purpose
Runs update/build/test cycles at regular time intervals across a date range instead of across explicit patch identifiers.

## Important APIs/Data Structures
Configuration variables include `LOW_DATE`, `HIGH_DATE`, `INTERVAL`, `REG_UPDATE`, `REG_BUILD`, and `REG_TEST`. Internally it converts dates to epoch seconds and back through `make_date()`.

## Control Flow
After config validation, the script converts the date bounds into epoch seconds, loops from low to high in `INTERVAL` increments, checks for a stop file, formats the current timestamp into a UTC date string, and invokes the configured update/build/test helpers for each step.

## Dependencies
Requires GNU `date` semantics for `+%s --date`, Bash arithmetic, and the configured helper scripts.

## Integration Points
This is a coarse scanning tool for date-based regression analysis, often used before narrowing the interval with `reg_search`.

## Risks
Its correctness depends on date-to-revision mapping inside the configured update script, and large intervals can miss short-lived regressions between sampled points.

## Test/Build Signals
Progress messages and the per-date helper logs are the main signals. A clean finish prints `done`.
