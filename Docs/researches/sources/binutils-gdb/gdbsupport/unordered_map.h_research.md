# Research: sources/binutils-gdb/gdbsupport/unordered_map.h

Source group: `group-000416-b69360b4b02d`
Grouped report: `Docs/researches/groups/group-000416-b69360b4b02d_research.md`

## `sources/binutils-gdb/gdbsupport/unordered_map.h`
- Purpose: GDB wrapper that standardizes on `ankerl::unordered_dense::map` for `gdb::unordered_map`.
- Important symbols/config: `gdb::unordered_map<Key,T,...>` fixes allocator to `std::allocator<std::pair<Key,T>>` and bucket type to `bucket_type::standard`.
- Integration role: `unordered_string_map<T>` adds transparent lookup for `std::string` keys via `detail::unordered_string_map_hash` and `unordered_string_map_eq`, both accepting `std::string_view`.
- Risks/study notes: transparent lookup only works through the custom hash/equality aliases; callers relying on `std::unordered_map` quirks should note underlying semantics come from `unordered_dense` instead.
