# Research: sources/bpf-next/include/linux/xxhash.h

Source group: `group-003824-6ed8a4e44876`
Grouped report: `Docs/researches/groups/group-003824-6ed8a4e44876_research.md`

## `sources/bpf-next/include/linux/xxhash.h`
- Purpose: exposes kernel xxHash interfaces for fast 32-bit, 64-bit, and streaming hashing.
- Important symbols: single-shot APIs `xxh32()` and `xxh64()`; `xxhash()` chooses `xxh64` on 64-bit kernels and `xxh32` otherwise; `struct xxh64_state` is the opaque-but-sized streaming state used with `xxh64_reset()`, `xxh64_update()`, and `xxh64_digest()`.
- Dependencies/configuration: only includes `<linux/types.h>`, but `xxhash()` depends on `BITS_PER_LONG` for word-size dispatch.
- Integration role: provides a stable kernel wrapper around a known external hash algorithm without exposing implementation details here. The state struct layout allows stack/static embedding without heap allocation.
- Risks: callers must not inspect or mutate `struct xxh64_state` fields directly despite them being visible. `xxhash()` is intentionally machine-word-size dependent, so persisted or cross-machine hashes should use `xxh32`/`xxh64` explicitly instead.
- Study notes: this header is intentionally thin. The main thing to remember is the portability distinction between fixed-width hashes and the convenience `xxhash()` selector.
