# Research: sources/gcc/gcc/vec.h

## Purpose
`vec.h` is GCC's primary generic vector container framework. It provides allocation policies for heap and GC storage, two physical layouts (`vl_embed` and `vl_ptr`), rich inline mutation/query operations, stack-friendly `auto_vec`, ownership helpers such as `auto_delete_vec`, iteration macros, and lightweight slice/string views.

## Important APIs/Data Structures
- Core allocator/layout types:
  - `vec_prefix`: stores allocation and length metadata and declares growth/statistics helpers.
  - Layout tags `vl_embed` and `vl_ptr`.
  - Allocator tags `va_heap`, `va_gc`, `va_gc_atomic`.
- Main template families:
  - `vec<T, A, vl_embed>`: embedded trailing-array vector.
  - `vec<T, va_heap, vl_ptr>`: heap-managed pointer-to-embedded vector.
  - `auto_vec<T, N>` and `auto_vec<T, 0>`: RAII wrappers, optionally with inline auto storage.
- Helper wrappers/macros:
  - `vec_safe_*` free functions for nullable embedded-vector pointers.
  - `FOR_EACH_VEC_ELT`, `FOR_EACH_VEC_SAFE_ELT`, reverse variants, and `VEC_ORDERED_REMOVE_IF*`.
  - `vNULL`/`vnull` for zero-initialized vec construction.
- Ownership wrappers:
  - `auto_string_vec`
  - `auto_delete_vec<T>`
- Slice/view utilities:
  - `array_slice<T>`
  - `string_slice`

## Control Flow
1. Allocation flows through `va_heap::reserve` or `va_gc::reserve`, both using `vec_prefix::calculate_allocation` to choose capacity. Heap vectors may reallocate with `xrealloc`; GC vectors use `ggc_round_alloc_size` and `ggc_realloc`.
2. `vec<T, A, vl_embed>` is the core implementation. Operations like `quick_push`, `pop`, `truncate`, `quick_insert`, `ordered_remove`, `unordered_remove`, `block_remove`, `qsort`, `bsearch`, and `lower_bound` operate directly on trailing storage.
3. Nullable embedded vectors are manipulated through `vec_safe_*` helpers because GC-owned vectors are pointer-based and may need pointer updates on growth.
4. `vec<T, va_heap, vl_ptr>` forwards almost all behavior to an internal embedded vector pointer and adds dynamic growth via `reserve`, `safe_push`, `safe_insert`, and `safe_grow*`.
5. `auto_vec` wraps heap vectors with RAII. The `N > 0` specialization can start with inline auto storage and migrates to heap allocation only if needed; `release` truncates instead of freeing when storage is embedded in the object itself.
6. `array_slice` and `string_slice` provide non-owning views with an explicit invalid sentinel, making it possible to represent failure separately from empty results.

## Dependencies
- Uses low-level GCC allocation APIs (`xrealloc`, `ggc_free`, `ggc_realloc`, `ggc_round_alloc_size`) and memory-stat macros.
- Requires C++ type traits and assumes many operations only for trivially copyable/default-constructible/destructible types.
- The GC support functions `gt_ggc_mx` and `gt_pch_nx` integrate with GCC's GTY/PCH machinery.
- Out-of-line helpers in `vec.cc` provide statistics, growth math, and `string_slice` implementation details.

## Integration Points
- The container is pervasive GCC infrastructure, meant to hold trees, RTL nodes, integers, and pointer collections with either heap or GC ownership.
- GTY hooks let GC and PCH traverse vector contents correctly.
- `DEFINE_DEBUG_VEC` exposes GDB/debugger-friendly helpers for common vector types.
- `auto_delete_vec` and `auto_string_vec` provide ownership semantics where GCC still uses raw pointers instead of move-only smart pointers.
- `array_slice`/`string_slice` provide a local substitute for facilities like `std::span` and string views.

## Risks
- Many APIs rely on static assertions and comments rather than runtime enforcement. Using memmove-based operations on non-trivially copyable types is a correctness hazard.
- GC vectors require trivially destructible element types because collection will not run destructors.
- `auto_vec`'s inline-storage migration is subtle: `reserve` temporarily hides auto storage and manually copy-constructs old contents into heap storage.
- The space-efficient `vl_ptr` representation is intentionally POD-like; accidental introduction of richer constructors/destructors would break union-compatible assumptions.
- `safe_splice` on `vec<T, va_heap, vl_ptr>` reserves `src.length()` additional slots rather than total post-splice length; callers depend on existing headroom semantics and the forwarding implementation.

## Test/Build Signals
- Although most behavior is inline, `vec.cc` contains a substantial selftest suite that directly exercises this API.
- Conditional support for generator builds, GTY traversal, and PCH traversal are strong build signals that the header must remain compatible with multiple GCC subprograms.
- The heavy use of `static_assert`, `gcc_checking_assert`, and poisoned internal field names (`m_vec`, `m_vecpfx`, `m_vecdata`) shows the header actively defends its invariants in checking builds.

