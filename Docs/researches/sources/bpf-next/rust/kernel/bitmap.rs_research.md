# Research: sources/bpf-next/rust/kernel/bitmap.rs

Source group: `group-004162-3c6c4ffe1447`
Grouped report: `Docs/researches/groups/group-004162-3c6c4ffe1447_research.md`

## `sources/bpf-next/rust/kernel/bitmap.rs`
Purpose: Rust API over Linux bitmap primitives, split into borrowed `Bitmap` and owned `BitmapVec`, with inline representation for small bitmaps and heap allocation for larger ones.
Important symbols: unsafe constructors `from_raw`/`from_raw_mut`, inline-vs-pointer `BitmapRepr`, hardened bounds macros `bitmap_assert`/`bitmap_assert_return`, owned constructor `BitmapVec::new`, and operations like `set_bit`, `set_bit_atomic`, `clear_bit`, `copy_and_extend`, `next_bit`, `next_zero_bit`, `last_bit`.
Dependencies/integration: delegates almost everything to C bitmap helpers in `bindings`; behavior changes with `CONFIG_RUST_BITMAP_HARDENED`, `CONFIG_64BIT`, `CONFIG_CPUMASK_OFFSTACK`, and optional benchmark config for `fill_random`. KUnit tests cover borrow semantics, allocation, bounds handling, and search/copy behavior.
Risks/study notes: `Bitmap` is a ZST/slice-metadata trick over raw `unsigned long` storage, so the unsafe raw constructors are central. Non-hardened mode silently logs and returns on OOB mutation instead of panicking; atomic and non-atomic mutation must not be mixed unsafely.
