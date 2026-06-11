# Research: sources/bcc/src/lua/bcc/table.lua

Source group: `group-000074-152b87be3ebd`
Grouped report: `Docs/researches/groups/group-000074-152b87be3ebd_research.md`

## `sources/bcc/src/lua/bcc/table.lua`
- Purpose: Lua object model for BPF maps/tables, including hash/array/perf-event-array/stack-trace specializations and JSON-based type decoding.
- Important symbols: `BaseTable`, `HashTable`, `BaseArray`, `Array`, `PerfEventArray`, `StackTrace`, `NewTable()`, `_decode_table_type()`.
- Dependencies/config: FFI calls into module/table APIs, `bcc.vendor.json`, CPU count via `bcc.vendor.posix`, and perf-reader callbacks via LuaJIT `ffi.cast`.
- Integration role: turns raw map FDs and BCC-provided type descriptions into ergonomic Lua containers and perf-buffer endpoints.
- Risks: iterator logic for generic maps uses synthetic empty keys and assumes lookup semantics. `StackTrace` reuses a single leaf buffer and is explicitly not thread-safe. Callback lifetime management depends on storing casts in `_callbacks` to prevent GC.
