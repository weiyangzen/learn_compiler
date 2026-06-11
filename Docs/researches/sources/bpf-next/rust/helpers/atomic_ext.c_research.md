# Research: sources/bpf-next/rust/helpers/atomic_ext.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/atomic_ext.c`
Purpose: Adds helper coverage for non-`atomic_t` atomics like `s8`, `s16`, and pointer-sized read/set/xchg/try_cmpxchg primitives.

Important symbols/configuration: `GEN_READ_SET_HELPERS`, `GEN_XCHG_HELPERS`, `GEN_TRY_CMPXCHG_HELPERS`; helpers for `i8`, `i16`, and `ptr`.

Dependencies/integration: Uses `READ_ONCE`, `WRITE_ONCE`, `smp_load_acquire`, `smp_store_release`, `xchg*`, `try_cmpxchg*`. Included by `helpers.c`.

Risks: Architecture assumptions are documented but not enforced here; supported Rust architectures must provide the underlying primitives. Pointer helpers expose concurrency-sensitive raw-pointer manipulation.

Study notes: This complements `atomic.c` where kernel typed atomics are insufficient. The comments explain why the arch matrix matters.
