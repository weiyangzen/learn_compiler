# Research: sources/gcc/gcc/rtl-iter.h

## Purpose
`rtl-iter.h` defines reusable iterators for traversing an RTL expression and all of its recursive subexpressions. It provides a lightweight, allocation-minimizing abstraction that backend code can use to inspect or rewrite RTL trees without open-coding recursion.

## Important APIs/Data Structures
- `struct rtx_subrtx_bound_info { unsigned char start; unsigned char count; }`
  - Describes how subrtxes are laid out for an `rtx_code`.
- `rtx_all_subrtx_bounds[]` and `rtx_nonconst_subrtx_bounds[]`
  - External tables describing per-code traversal bounds.
- `leaf_code_p(enum rtx_code code)`: quick test for codes with no subrtxes.
- `template <typename T> class generic_subrtx_iterator`
  - Core iterator parameterized by access style.
  - Holds a small local worklist (`LOCAL_ELEMS = 16`) and spills to heap via `vec` only when needed.
  - Key methods: constructor, `operator*`, `at_end`, `next`, `skip_subrtxes`, `substitute`.
- Accessor specializations:
  - `const_rtx_accessor` -> `subrtx_iterator`
  - `rtx_var_accessor` -> `subrtx_var_iterator`
  - `rtx_ptr_accessor` -> `subrtx_ptr_iterator`
- Convenience macros:
  - `FOR_EACH_SUBRTX`
  - `FOR_EACH_SUBRTX_VAR`
  - `FOR_EACH_SUBRTX_PTR`

## Control Flow
The iterator starts with a current node and an empty worklist. Each call to `next()` either:
1. honors a prior `substitute` request by keeping the substituted node as current,
2. skips descending if `skip_subrtxes()` was requested,
3. otherwise discovers the current node's children and pushes them onto the worklist.

The fast path uses the precomputed bounds tables to handle contiguous `XEXP` blocks without fully decoding the RTL format each time. When the simple bound description is insufficient, or the queue would overflow the local stack buffer, `add_subrtxes_to_queue` handles the general case and may force the iterator to use heap storage.

Traversal order is intentionally "arbitrary" rather than source-order-stable; the implementation optimizes for efficient whole-tree visitation. The pointer-based accessor variant exposes writable `rtx *` locations, enabling in-place substitution by clients.

## Dependencies
- Requires core RTL layout definitions (`rtx`, `rtunion`, `GET_CODE`, `u.fld`, etc.).
- Uses GCC vector utilities (`vec<...>`).
- Relies on externally defined bounds tables generated elsewhere in GCC.

## Integration Points
- This header is a generic utility used by RTL analysis and transformation code across the backend.
- The `NONCONST` bounds mode allows callers to treat constants as leaves, which is useful for many mutation/inspection passes that only care about nonconstant structure.
- The pointer iterator variant integrates especially well with rewriting code that wants addresses of subexpressions rather than copies of nodes.

## Risks
- Traversal order is not semantic order; clients must not assume deterministic operand sequencing beyond "all subrtxes will be visited".
- The macros rely on caller-managed iterator arrays that must not be shared by concurrent iterations.
- `substitute` and `skip_subrtxes` alter control flow subtly; misuse can produce missed visits or unexpected rewrites.
- Heap allocation is rare but possible on large/complex RTL trees, so "no allocation" is an optimization goal, not a guarantee.

## Test/Build Signals
- The file is header-only for visible logic, so build success depends on template instantiation in consumers.
- The split between local stack storage and heap fallback is a performance signal rather than a correctness API.
- No selftests are present here; correctness is exercised indirectly by the many RTL passes that traverse trees through these iterators.
