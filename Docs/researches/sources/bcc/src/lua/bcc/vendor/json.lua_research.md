# Research: sources/bcc/src/lua/bcc/vendor/json.lua

Source group: `group-000075-33d2ba93b1b4`
Grouped report: `Docs/researches/groups/group-000075-33d2ba93b1b4_research.md`

## `sources/bcc/src/lua/bcc/vendor/json.lua`
Purpose: compact pure-Lua JSON encoder/decoder.

Important symbols/configuration: `json.stringify()` distinguishes arrays vs objects via `kind_of`; `json.parse()` recursively parses objects, arrays, strings, numbers, booleans, and `null`. `json.null` is a sentinel table preserving JSON nulls in parsed structures.

Dependencies/integration: no external dependencies; fully self-contained vendored utility. Suitable for embedding in tools without C JSON bindings.

Risks: parser explicitly does not handle `\u` Unicode escape decoding. `parse_str_val` is recursive per character, which is simple but can be expensive or stack-heavy for very long strings. Object key ordering on stringify follows Lua `pairs`, so output is nondeterministic.

Study notes: empty tables serialize as objects, not arrays. Number parsing is permissive but delegates final validity to `tonumber`.
