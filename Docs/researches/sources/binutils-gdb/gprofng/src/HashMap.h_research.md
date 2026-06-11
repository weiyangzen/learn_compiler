# Research: sources/binutils-gdb/gprofng/src/HashMap.h

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/HashMap.h`
- Purpose: generic chained hash map with a side `Vector<Value_t>` storing inserted values; includes specializations for `char*`, `uint64_t`, `Histable*`, and `MemObj*`.
- Important design points:
  - key helpers are specialized free templates: `get_hash_code`, `is_equals`, `copy_key`, `delete_key`.
  - `put()` overwrites first matching key’s value but still appends every value to `vals`.
  - `get(key,val)` is multimap-like: if same key exists, it preserves the first value as canonical and can insert additional values after it.
  - `values(key)` returns all values for a key; `values()` exposes the insertion vector.
- Dependencies: `Vector`, `StringBuilder`, `util`, `Histable`, `MemObject`.
- Integration role: used for file/module/object lookup and some one-to-many mappings.
- Risks: `vals` is not pruned on `remove()`/`clear()` semantics beyond reset; `containsKey()` assumes `Value_t` is pointer-like/null-comparable; `dump()` assumes `Value_t` has `get_name()` and `%p` suitability.
