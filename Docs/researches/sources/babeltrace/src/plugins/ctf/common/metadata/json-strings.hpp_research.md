# Research: sources/babeltrace/src/plugins/ctf/common/metadata/json-strings.hpp

Source group: `group-000027-c0a9d2f3efe3`
Grouped report: `Docs/researches/groups/group-000027-c0a9d2f3efe3_research.md`

## `sources/babeltrace/src/plugins/ctf/common/metadata/json-strings.hpp`
- Purpose: centralizes JSON key/value literals for CTF metadata serialization/parsing.
- Important symbols: a large set of `inline constexpr auto` string constants under `ctf::jsonstr`, covering field-class kinds, structural keys, clock/data-stream/event-record concepts, encodings, byte/bit orders, roles, and log levels.
- Dependencies: none beyond the header guard and namespace.
- Integration role: avoids duplicated string literals across metadata JSON readers/writers and reduces typo risk when mapping IR concepts to JSON.
- Risks/study notes: this file is purely declarative, but it implicitly defines a wire-format vocabulary. Renaming constants or changing values would be schema-breaking. The namespace includes both keys (`type`, `attributes`) and enum-like values (`utf-8`, `big-endian`), so callers must use the right class of token.
