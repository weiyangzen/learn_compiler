# Research: sources/bpf-next/lib/uuid.c

Source group: `group-003987-0417c2c8ad09`
Grouped report: `Docs/researches/groups/group-003987-0417c2c8ad09_research.md`

## `sources/bpf-next/lib/uuid.c`
Purpose: unified UUID/GUID generation, validation, and parsing. It exports null constants, random generators, string validation, and binary parsing for both layout conventions.

Important symbols/config: `guid_null`, `uuid_null`, `guid_index`, `uuid_index`, `generate_random_uuid`, `generate_random_guid`, `guid_gen`, `uuid_gen`, `uuid_is_valid`, `guid_parse`, and `uuid_parse`. Random generators set version 4 and DCE variant bits at different byte offsets for GUID vs UUID layouts.

Dependencies/integration: depends on randomness, hex parsing, and public `<linux/uuid.h>` types. Parsing funnels through `__uuid_parse()` with index tables defining byte order.

Risks/study notes: `uuid_is_valid()` only validates the 36-character format and hex content; it does not check version/variant semantics. The byte-index tables are the core endian/layout distinction and are what the KUnit tests are really defending.
