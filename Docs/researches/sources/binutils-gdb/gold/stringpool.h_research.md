# Research: sources/binutils-gdb/gold/stringpool.h

Source group: `group-000444-ad15f161614f`
Grouped report: `Docs/researches/groups/group-000444-ad15f161614f_research.md`

## `sources/binutils-gdb/gold/stringpool.h`
Purpose: public declarations for gold’s string pool and its supporting chunked vector, with API contracts for interning, stable keys, string-table offset assignment, and output.

Important symbols/configuration:
- `string_length` is generic with a `char` specialization using `strlen`.
- `Chunked_vector<Element>` is a simple non-iterator container that stores large vectors in 8192-element chunks; it backs `Key -> offset` mapping.
- `Stringpool_template<Stringpool_char>` exposes:
  - `Key` for stable reproducible identifiers.
  - `set_no_zero_null()` to disable reserved offset 0.
  - `set_optimize()` to force suffix optimization.
  - `add`, `add_with_length`, `find`.
  - `set_string_offsets`, `get_offset*`, `get_strtab_size`, `write`, `write_to_buffer`, `print_stats`.
- Private internals worth noting:
  - `Hashkey` caches `string`, `length`, and precomputed `hash_code`.
  - `Stringpool_hash` hashes by cached `hash_code`.
  - `Stringpool_eq` compares hash, length, and string bytes.
  - `Key_to_offset` is a `Chunked_vector<section_offset_type>`.
  - `Stringdata` is the slab node storing canonical string bytes.

Dependencies:
- Requires standard containers `<string>`, `<list>`, `<vector>`.
- Uses gold types/macros not declared here, including `section_offset_type`, `section_size_type`, `Unordered_map`, `gold_assert`, and `Output_file`.

Integration role:
- Defines a reusable linker primitive for symbol names, section names, and wide-string merging.
- Provides deterministic key semantics across linker runs even when raw pointers are not reproducible.

Risks:
- Copy/assignment are deliberately disabled privately; ownership is manual and non-copyable.
- `get_offset_from_key` assumes `k` is in range and that offsets were already established.
- `set_no_zero_null()` must be called only before any insertion; it asserts on misuse.
- `Chunked_vector` optimizes allocation stability but is not STL-compatible beyond basic indexing/push/reserve.

Study notes:
- This header explains the design intent clearly: uniqueness by pointer identity, deterministic keys, optional copying, and suffix reuse in final strtab layout.
- Read alongside `stringpool.cc`; the header describes the invariants, while the `.cc` reveals the storage and optimization strategy.
