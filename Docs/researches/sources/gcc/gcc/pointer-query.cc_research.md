# Research: sources/gcc/gcc/pointer-query.cc

## Purpose
`pointer-query.cc` implements GCC's object-size and pointer-target inference helpers used primarily for diagnostics. It computes what object a pointer expression may reference, the byte-offset range into that object, and the remaining size range, while caching SSA-based results through `pointer_query`.

## Important APIs/data structures
- `access_ref` is the core result record:
  - `ref` identifies the referenced object or representative expression.
  - `offrng`, `sizrng`, and `offmax` track offset and size ranges.
  - flags such as `base0`, `parmarray`, `trail1special`, and `ref_nullptr_p` refine interpretation.
- `pointer_query` provides a two-level SSA cache keyed by `SSA_NAME_VERSION` and object-size type bit.
- `ssa_name_limit_t` prevents unbounded recursion through SSA def-use chains and PHI cycles.
- Public functions include `get_size_range`, `gimple_call_alloc_size`, `compute_objsize`, `field_at_offset`, `array_elt_at_offset`, and `build_printable_array_type`.
- Internal helpers such as `handle_decl`, `handle_array_ref`, `handle_component_ref`, `handle_mem_ref`, `handle_ssa_name`, `handle_min_max_size`, and `compute_objsize_r` perform recursive case analysis on tree expressions.

## Control flow
- `get_size_range` normalizes value-range information into valid nonnegative size ranges, with special handling for anti-ranges, signedness, and flags like `SR_ALLOW_ZERO` and `SR_USE_LARGEST`.
- `gimple_call_alloc_size` recognizes allocation functions through the `alloc_size` attribute or `BUILT_IN_ALLOCA_WITH_ALIGN`, then multiplies and clamps argument ranges to `sizetype`.
- `compute_objsize` is the public wrapper:
  - resets `access_ref`,
  - creates an `ssa_name_limit_t`,
  - delegates to `compute_objsize_r`,
  - converts the remaining size into a `sizetype` tree.
- `compute_objsize_r` is a recursive dispatcher over tree codes:
  - `DECL_P` goes to `handle_decl`,
  - `ADDR_EXPR`, `ARRAY_REF`, `COMPONENT_REF`, `MEM_REF`, `TARGET_MEM_REF`, `POINTER_PLUS_EXPR`, `VIEW_CONVERT_EXPR`, `SSA_NAME`, `INTEGER_CST`, and `STRING_CST` each have specialized handling,
  - unknown forms fall back to an unknown-object/max-size result.
- `handle_ssa_name` is the most integration-heavy branch:
  - uses `pointer_query` cache when available,
  - recognizes allocation calls,
  - models functions returning one of their pointer arguments,
  - extracts array-size facts from function parameters,
  - resolves PHIs and `MIN_EXPR`/`MAX_EXPR`,
  - propagates pointer arithmetic offsets.
- `access_ref::inform_access` converts the inferred object/offset/size data into targeted diagnostic notes, recursively expanding PHI alternatives when needed.
- `field_at_offset` and `array_elt_at_offset` walk aggregate layouts to translate byte offsets back to fields or elements.

## Dependencies
- Direct includes show the file depends on GCC tree, gimple, range, folding, attribute, string, and target infrastructure: `tree.h`, `gimple.h`, `tree-vrp.h`, `tree-object-size.h`, `tree-ssa-strlen.h`, `gimple-range.h`, `attribs.h`, `attr-fnspec.h`, `target.h`, and others.
- Relies on [`pointer-query.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/pointer-query.h) for class declarations.
- Uses polynomial/offset integer facilities indirectly through `offset_int`, `wide_int`, and `max_object_size()`, which connect it conceptually to the `poly-int` layer.

## Integration points
- Intended for diagnostics rather than optimization; the file states this explicitly in the comment on `compute_objsize_r`.
- Integrates with built-in function reasoning by recognizing memcpy-family, string-family, and allocation-like calls.
- Integrates with Ranger/range queries via `range_query *rvals` stored in `pointer_query`.
- Integrates with function-attribute metadata through `alloc_size`, argument access attributes, and function specs.
- Produces location-aware diagnostic notes through `inform`, using object identity gathered from SSA, declarations, calls, and aggregate members.

## Risks
- Recursive reasoning is complex and deliberately bounded. If callers pass null recursion tracking in the wrong place, the code comments note the danger of unbounded recursion.
- Cache correctness is subtle: the cache key only distinguishes SSA version and low bit of `ostype`; qualifier-following cases above `ostype > 1` intentionally avoid some caching because results are context-sensitive.
- PHI, `MIN_EXPR`, and `MAX_EXPR` handling can degrade to permissive unknown-object ranges, which is safer for diagnostics but can reduce precision sharply.
- Several fallbacks clamp to `max_object_size()` or full `ptrdiff_t` offset ranges; this avoids false precision but risks vague or noisy diagnostics.
- The file contains explicit heuristics for null pointers, vector MEM_REFs, trailing one-element arrays, and function-returned pointers. Those heuristics are practical but fragile around front-end and mid-end representation changes.

## Test/build signals
- The file exposes debug-oriented signals through `pointer_query::dump` and `access_ref::dump`.
- There is no local selftest block or standalone driver here. Validation comes from successful compilation of many tree/gimple cases and from diagnostic quality in object-size warnings.
- The heavy use of assertions (`gcc_assert`, `gcc_checking_assert`) indicates that checking builds are expected to catch invariant violations during compiler runs.
