# Research: sources/babeltrace/src/common/uuid.c

Source group: `group-000011-149f36b0923d`
Grouped report: `Docs/researches/groups/group-000011-149f36b0923d_research.md`

## `sources/babeltrace/src/common/uuid.c`
- Purpose: implements UUID generation, formatting, parsing, compare, and copy.
- Important symbols/configuration: `bt_uuid_generate()` uses GLib `GRand` and stamps RFC 4122 version 4 and variant bits; `bt_uuid_to_str()` formats with `BT_UUID_FMT`; `bt_uuid_from_str()` parses fixed-width textual UUIDs via `sscanf`.
- Dependencies/integration: depends on `common/uuid.h` and assertion macros; paired with the type/format macros in `uuid.h`.
- Risks: randomness quality is whatever `GRand` provides, not a cryptographic source; parser requires exact 36-character range and does not tolerate alternate UUID spellings.
- Study notes: `bt_uuid_from_str()` scans into a temporary buffer first to avoid partial writes on parse failure.
