# Research: sources/babeltrace/tests/cli/test_trimmer.py

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/cli/test_trimmer.py`
- Purpose: verifies time-range trimming behavior for many timestamp formats, timezones, and invalid input strings.
- Key symbols/config: `_count_output_lines()`; success matrices for GMT and EST (`extra_env={"TZ": "EST5"}`) cover relative times, absolute times, partial precision, and seconds-from-origin; failure matrix checks malformed dates/timestamps and requires `Invalid date/time format` on `stderr`.
- Dependencies/integration/risks: depends on CLI utils and the `wk-heartbeat-u` trace. This is a strong behavioral spec for parser/timezone handling; line-count assertions assume one output line per event.
