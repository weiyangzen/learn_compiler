# Research: sources/bpf-next/fs/udf/udftime.c

Source group: `group-003680-d3a5df2c4ef6`
Grouped report: `Docs/researches/groups/group-003680-d3a5df2c4ef6_research.md`

## `sources/bpf-next/fs/udf/udftime.c`
- **Purpose:** Convert between UDF on-disk timestamps and Linux `timespec64`.
- **Key symbols:** `udf_disk_stamp_to_time()` decodes `typeAndTimezone`, applies timezone offset, and sanitizes bogus subsecond fields; `udf_time_to_disk_stamp()` encodes local timezone via `sys_tz` and splits nanoseconds into centiseconds / hundreds of microseconds / microseconds.
- **Dependencies / integration:** Used by `super.c` for volume-recording times and likely by inode code elsewhere for file timestamps.
- **Risks / study notes:** Leap seconds are explicitly ignored. Timezone handling follows the UDF field rather than assuming UTC, which matters when validating mounted-media timestamps.
