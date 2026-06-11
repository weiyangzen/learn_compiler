# Research: sources/binutils-gdb/gdbsupport/unordered_dense/unordered_dense.h

Source group: `group-000416-b69360b4b02d`
Grouped report: `Docs/researches/groups/group-000416-b69360b4b02d_research.md`

## `sources/binutils-gdb/gdbsupport/unordered_dense/unordered_dense.h`
- Purpose: vendored `ankerl::unordered_dense` v4.8.0 implementing dense robin-hood hash `map`/`set` plus segmented variants; it stores values densely in `m_values` and keeps bucket metadata separately for fast iteration and compact memory use.
- Important symbols/config: version macros and inline namespace for API/ABI isolation; compiler/exception/packing macros; `detail::wyhash` plus `hash<>` specializations for strings, views, pointers, enums, tuples, pairs, and integer-like types; `bucket_type::{standard,big}` encode probe distance plus 1-byte fingerprint; `segmented_vector` is a custom block-based container used when `IsSegmented=true`.
- Core integration logic: `detail::table<...>` unifies map/set behavior via `T=void`, supports transparent lookup when both `Hash` and `KeyEqual` expose `is_transparent`, and implements robin-hood insertion, backward-shift deletion, dense-value erase-by-swap, rehash/reserve/load-factor control, `replace_key`, `extract`, and `std::erase_if` extension.
- Risks/study notes: hash bytes are explicitly little-endian/host-order dependent, so hashes are not portable across endian variants; `bucket_type::big` is packed and ABI-sensitive; erase/extract reorder `m_values` and invalidate positional assumptions; move/copy paths depend on allocator equality; performance/behavior relies on `Hash::is_avalanching`, `max_load_factor`, and whether segmented storage is selected.
