# Research: sources/gcc/gcc/bitmap.h

## Purpose
`bitmap.h` declares GCC’s sparse, dynamically sized bitmap abstraction and a large amount of inline support code around it. The header defines the data model, documents the list/tree dual representation and complexity expectations, provides iteration macros and helpers, offers RAII/view wrappers, and exposes the API implemented in `bitmap.cc`.

## Important APIs/data structures
- `class bitmap_usage`
  - Extends memory-usage accounting with bitmap-specific search metrics.
- Fundamental storage constants:
  - `BITMAP_WORD`
  - `BITMAP_WORD_BITS`
  - `BITMAP_ELEMENT_WORDS`
  - `BITMAP_ELEMENT_ALL_BITS`
- Storage structures:
  - `struct bitmap_obstack`
  - `struct bitmap_element`
  - `class bitmap_head`
    - Tracks current index cache, representation mode, allocation descriptor, first/current element, and owning obstack.
- Public bitmap operations declared here and implemented in `bitmap.cc`:
  - lifecycle/allocation: `bitmap_initialize`, `bitmap_release`, `bitmap_alloc`, `bitmap_gc_alloc`, `bitmap_obstack_free`
  - representation conversion: `bitmap_list_view`, `bitmap_tree_view`
  - mutation/query: `bitmap_clear`, `bitmap_copy`, `bitmap_move`, `bitmap_set_bit`, `bitmap_clear_bit`, `bitmap_bit_p`, `bitmap_set_range`, `bitmap_clear_range`
  - algebra: `bitmap_and`, `bitmap_ior`, `bitmap_xor`, `bitmap_and_compl`, `bitmap_ior_and_into`, `bitmap_ior_and_compl`, `bitmap_ior_and_compl_into`
  - summary/debug: `bitmap_count_bits`, `bitmap_first_set_bit`, `bitmap_last_set_bit`, `bitmap_hash`, `bitmap_print`, `debug_bitmap`
- Iteration support:
  - `struct bitmap_iterator`
  - inline iterator routines `bmp_iter_set_init`, `bmp_iter_and_init`, `bmp_iter_and_compl_init`, `bmp_iter_next`, `bmp_iter_set`, `bmp_iter_and`, `bmp_iter_and_compl`
  - macros `EXECUTE_IF_SET_IN_BITMAP`, `EXECUTE_IF_AND_IN_BITMAP`, `EXECUTE_IF_AND_COMPL_IN_BITMAP`
- Convenience wrappers:
  - `class auto_bitmap`
  - `base_bitmap_view` / `bitmap_view`

## Control flow
- Representation/documentation layer:
  - The header explicitly describes when linked-list form or splay-tree form is appropriate, including asymptotic tradeoffs and which operations each form supports efficiently.
- Initialization/lifetime layer:
  - `bitmap_initialize` zeroes structural state, binds an obstack, and optionally registers statistics.
  - `bitmap_release` clears elements and poisons the obstack pointer with `bitmap_head::crashme` so released heads are not mistaken for valid GC bitmaps.
- Iteration layer:
  - Iterator initializers align the starting bit with the correct element/word and seed `bitmap_iterator.bits`.
  - Advancement functions use word-level skipping and builtin trailing-zero counting where available to jump directly to the next set bit.
  - Specialized AND and AND-complement iterators synchronize two sorted element streams without materializing intermediate sets.
- View layer:
  - `bitmap_view` builds a read-only `bitmap_head` over an integer array by synthesizing `bitmap_element` nodes only for nonzero chunks, letting generic bitmap consumers read compact fixed storage as if it were a sparse bitmap.

## Dependencies
- Includes `obstack.h` and `array-traits.h`.
- Depends on GCC infrastructure types and macros not declared locally, including GTY annotations, `mem_usage`, `mem_alloc_description`, `hashval_t`, `STATIC_ASSERT`, `CEIL`, and memory-statistics macros.
- Paired with `bitmap.cc` for out-of-line implementation and with GTY-generated support for GC/PCH handling.

## Integration points
- The API is used across GCC wherever sparse integer sets are needed, especially dataflow-style analyses.
- The iteration macros are designed to embed directly in pass code, which makes this header a high-frequency include and an important performance surface.
- `auto_bitmap` allows stack-scoped ownership without exposing callers to manual clear/free patterns.
- `bitmap_view` lets code reuse bitmap-based algorithms over preexisting integer masks or constant arrays without copying into heap-backed bitmaps.

## Risks
- The API exposes both list and tree views; callers that assume enumeration support must ensure the bitmap is not in tree form.
- Many routines are inline and macro-based, so misuse can become silent performance or correctness bugs rather than link-time failures.
- Modifying a bitmap during iteration is only partially supported and subject to strict rules documented in the header; violations can skip or duplicate visited bits.
- `bitmap_head` caches the last accessed element/index. Any implementation bug that leaves cache and structure out of sync would create hard-to-debug lookup failures.
- `bitmap_view` relies on exact packing assumptions between array element size and bitmap element layout; those assumptions are guarded, but they are still a portability-sensitive integration point.

## Test/build signals
- This header contains significant executable inline logic, so correctness is validated both by consumers instantiating/including it and by the selftests compiled from `bitmap.cc`.
- Compatibility hooks like `BITMAP_FREE`, iterator macros, and `auto_bitmap` indicate the header is intended for widespread use in existing GCC code patterns.
- The presence of GTY annotations on `bitmap_element` and `bitmap_head` is a build signal that the header participates in GCC’s generated GC/PCH machinery.
