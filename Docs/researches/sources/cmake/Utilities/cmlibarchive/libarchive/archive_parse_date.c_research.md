# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_parse_date.c

## Purpose
Parses human-readable date and time expressions into `time_t` values for libarchive features that accept flexible date syntax.

## Important APIs/data structures
- `archive_parse_date(time_t now, const char *p)`: exported parser entry point.
- `struct gdstate`: parser state with token cursor, seen-field counters, absolute date/time fields, timezone/DST state, and relative offsets.
- `struct token`: token type plus numeric value.
- Phrase recognizers: `timephrase`, `zonephrase`, `datephrase`, `relunitphrase`, `dayphrase`, and `phrase`.
- Tokenization helpers: `consume_unsigned_number`, `nexttoken`.
- Time helpers: `DSTcorrect`, `RelativeMonth`, `difftm`, `parse_unix_epoch`.

## Control flow
The parser first handles a direct Unix-epoch form if present, then tokenizes the input string into numbers, punctuation, month/day names, timezone names, AM/PM markers, and relative-unit keywords. A recursive-descent style loop repeatedly tries phrase recognizers, each of which consumes a specific shape such as `hh:mm`, `yyyy-mm-dd`, `next Tuesday`, or `3 days ago`. The final `gdstate` is validated for duplicate or conflicting phrase classes, converted into a `struct tm` seeded from `now`, adjusted for timezone and DST, and then offset by relative month/second deltas. Helper routines compensate for DST transitions and for month arithmetic that cannot be expressed as a fixed second count.

## Dependencies
- Standard C library: character classification, string handling, `time.h` conversion APIs.
- `archive.h` for the exported declaration and build integration.
- An optional standalone `main` test harness enabled when `CM_PARSE_DATE` is not suppressing it.

## Integration points
This parser is used by matching/filtering code such as `archive_match.c` and potentially other libarchive options that accept user-facing date expressions. The public-domain grammar makes it a reusable utility within the library.

## Risks
Date parsing is inherently ambiguous, and this file intentionally supports many informal syntaxes, so locale assumptions and ambiguous numeric forms can surprise callers. Results depend on platform `time_t`, timezone rules, and C library `mktime` behavior, which can vary around DST boundaries and overflows. The function returns `-1` on failure, which collides with a valid epoch-adjacent timestamp on some systems.

## Test/build signals
Strong tests should cover ISO dates, slash dates, AM/PM times, numeric timezone offsets, named timezones, relative expressions, weekday phrases, Unix epoch syntax, DST transitions, malformed input, and duplicate phrase rejection. Build signals include successful compilation both as a library source and with the optional standalone harness.

