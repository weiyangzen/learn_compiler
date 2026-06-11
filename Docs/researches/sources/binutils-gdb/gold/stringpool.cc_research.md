# Research: sources/binutils-gdb/gold/stringpool.cc

Source group: `group-000444-ad15f161614f`
Grouped report: `Docs/researches/groups/group-000444-ad15f161614f_research.md`

## `sources/binutils-gdb/gold/stringpool.cc`
Purpose: implementation of gold’s deduplicating string pool, including canonical string storage, stable key assignment, optional ELF string-table suffix sharing, and output emission.

Important symbols/configuration:
- `Stringpool_template<Stringpool_char>` is the implementation for `char`, `char16_t`, and `char32_t`.
- Constructor enables suffix optimization only when options are valid, `-O2+` is active, and `addralign <= sizeof(Stringpool_char)`.
- `add_with_length` is the core insertion path: assigns a deterministic `Key`, deduplicates via hash table, optionally copies storage, and records future string-table offsets.
- `add_string` manages backing storage in `Stringdata` slabs, using a 1000-byte small-buffer chunk policy.
- `set_string_offsets` converts the pool into ELF-strtab offsets; in optimized mode it sorts reversed strings to reuse suffixes.
- `write_to_buffer` and `write` materialize the final string table.
- `reserve` is performance-sensitive and contains compatibility branches for different unordered-map implementations.

Dependencies:
- Uses `Output_file` from `output.h` for emission.
- Reads optimization settings via `parameters.h`.
- Relies on `stringpool.h` for data structures and on gold helpers like `gold::string_hash` and `align_address` via included headers.

Integration role:
- Serves as a common linker utility for symbol/string tables where canonical pointers, reproducible keys, and compact string-table layout matter.
- Separates “interning” from “final strtab layout”: callers may store keys while later asking for offsets after `set_string_offsets()`.

Risks:
- After `set_string_offsets()`, adding new strings is forbidden; code asserts rather than recovering.
- Manual slab management uses `new char[]` plus `reinterpret_cast`, so layout assumptions around `Stringdata` are low-level.
- Suffix optimization trades CPU for size and is intentionally disabled unless optimization is high enough.
- `copy=false` requires caller-owned string lifetime until canonical insertion completes; `copy=true` avoids that but uses a two-step lookup/insert flow.
- Alignment affects whether suffix sharing is legal; misreading `addralign_` can explain “missing” dedup wins.

Study notes:
- The main conceptual split is: deduplicate first, assign stable keys immediately, assign final offsets later.
- Offset 0 is optionally reserved for the empty string to match ELF `SHT_STRTAB` expectations.
- The reversed-string sort is the key size optimization: longer strings are laid out before suffix strings so the latter can point into the former.
