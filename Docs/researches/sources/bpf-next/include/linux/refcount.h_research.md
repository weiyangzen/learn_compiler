# Research: sources/bpf-next/include/linux/refcount.h

Source group: `group-003806-dfad2a687614`
Grouped report: `Docs/researches/groups/group-003806-dfad2a687614_research.md`

## `sources/bpf-next/include/linux/refcount.h`
Purpose: hardened reference-count API specialized from `atomic_t`, with saturation instead of wraparound and carefully documented memory-ordering semantics. It is the kernel’s general safer replacement for ad hoc atomic refcounts.

Important symbols/config: `REFCOUNT_SATURATED`, `enum refcount_saturation_type`, and warning hook `refcount_warn_saturate()` define the failure model. Inline ops cover set/read, increment/add variants, not-zero acquire variants for `SLAB_TYPESAFE_BY_RCU` patterns, and decrement/subtract variants with release and acquire-on-zero semantics.

Dependencies/integration: built atop atomic primitives and `refcount_types.h`; APIs are designed to compose with locks, RCU, and alloc/free reuse rules. Several higher-level helpers (`refcount_dec_and_lock*`) are declared out of line.

Risks/study notes: this header’s top comment is essential. The saturation model is intentionally racy-but-safe within bounded assumptions; callers must choose acquire variants when object memory reuse is possible.
