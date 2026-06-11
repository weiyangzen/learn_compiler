# Research: sources/bpf-next/tools/perf/util/hashmap.h

Source group: `group-004552-3822d00cc400`
Grouped report: `Docs/researches/groups/group-004552-3822d00cc400_research.md`

## `sources/bpf-next/tools/perf/util/hashmap.h`
- Purpose: public hashmap API, type-polymorphic casting macros, hashing helpers, and iteration macros.
- Important symbols/config:
  - `hash_bits()` uses multiplicative hashing; `str_hash()` is the shared string hash.
  - `hashmap_hash_fn` / `hashmap_equal_fn` operate on `long`-sized keys.
  - `struct hashmap_entry` exposes both integer and pointer views through unions.
  - Insert-strategy enum: `ADD`, `SET`, `UPDATE`, `APPEND`.
  - Safety macro `hashmap_cast_ptr()` enforces that out-parameters point to `long`-sized slots.
  - Iteration macros cover whole-map and per-key traversal, including safe removal forms.
- Dependencies: standard headers only.
- Integration role: the generic API layer that lets perf code use the same implementation for strings, pointers, integers, and multimaps.
- Risks:
  - Macro-heavy interface depends on C type sizes and can be opaque in debugger output.
  - Caller misuse of ownership or type assumptions can compile cleanly yet mis-handle memory.
- Study notes:
  - Understanding the `long`/pointer punning model is essential before modifying callers.
  - `HASHMAP_APPEND` effectively turns the container into a multimap; iteration macros matter for correctness.
