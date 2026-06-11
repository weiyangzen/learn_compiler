# Research: sources/binutils-gdb/gprofng/src/CacheMap.h

Source group: `group-000463-135b0c11daa7`
Grouped report: `Docs/researches/groups/group-000463-135b0c11daa7_research.md`

## `sources/binutils-gdb/gprofng/src/CacheMap.h`
- Purpose: simple high-speed, lossy hash map template for pointer/integer-like keys and values.
- Important symbols/config:
  - Assumptions are explicit: only equality lookup, external ownership of keys/values, `(Key_t)0` and `(Value_t)0` are invalid.
  - Uses chunked growth from `INIT_SIZE` (`1<<14`) up to `MAX_SIZE` (`1<<20`).
  - `put()`, `get()`, `remove()` all map through a single hashed entry slot; there is no collision chain.
- Dependencies/integration:
  - Inherits `Map<Key_t, Value_t>` and only supports `REL_EQ`.
  - Includes `vec.h` and `Map.h`, though logic is self-contained.
- Integration role: fast cache where occasional overwrites/misses are acceptable, e.g. call-stack hash memoization.
- Risks:
  - Not a general-purpose map: collisions overwrite prior entries, `remove()` does not clear `key`, and there is no load-factor management beyond chunk expansion.
  - `hash()` assumes `Key_t` is shift/xor-friendly; non-integral keys would be unsafe.
- Study notes: this is effectively a direct-mapped cache with resizing, not a correctness-preserving associative container.
