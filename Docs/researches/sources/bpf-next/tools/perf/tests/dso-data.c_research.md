# Research: sources/bpf-next/tools/perf/tests/dso-data.c

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/tests/dso-data.c`
- Purpose: validates DSO data reads, cache behavior, and fd-limit eviction/reopen logic.
- Important symbols/config: `test_file()` creates predictable temp contents, `offsets[]` defines exact read expectations, `test__dso_data_cache()` stresses the open-fd cache, and `test__dso_data_reopen()` verifies eviction/reopen order under low `RLIMIT_NOFILE`.
- Dependencies/integration: uses `dso__data_read_offset`, `dsos` container management, `/proc/self/fd` counting, and explicit `setrlimit()`.
- Risks/study notes: the tests mutate process-wide fd limits and rely on Linux `/proc`; this file is a good guide to perf’s DSO file-cache policy under resource pressure.
