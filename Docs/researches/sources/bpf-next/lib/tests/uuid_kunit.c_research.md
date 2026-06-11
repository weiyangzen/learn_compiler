# Research: sources/bpf-next/lib/tests/uuid_kunit.c

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/tests/uuid_kunit.c`
Purpose: parses known-good and known-bad UUID/GUID strings and compares against expected binary layouts. It separately tests little-endian GUID parsing and big-endian UUID parsing.

Important symbols/config: `struct test_uuid_data`, `GUID_INIT`, `UUID_INIT`, `guid_parse()`, `uuid_parse()`, and the invalid string table. The distinction between `.le` and `.be` encodings is the key correctness target.

Dependencies/integration: depends on `<linux/uuid.h>` plus KUnit. It is a direct regression companion to `lib/uuid.c`.

Risks/study notes: invalid coverage is format-oriented only; it does not test random generation or case variations. The section is especially useful for studying index-mapping differences between GUID and UUID byte order.
