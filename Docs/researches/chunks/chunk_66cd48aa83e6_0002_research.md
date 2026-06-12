# Chunk Research: chunk_66cd48aa83e6_0002

Source path: `sources/llvm-project/polly/lib/External/isl/isl_aff.c`
Line range: 9734-10067

## Scope

This chunk is the final slice of `isl_aff.c`. It starts inside the tail of `isl_multi_union_pw_aff_apply_pw_multi_aff`, then defines helpers and public APIs for multi-union piecewise affine pullback, extraction of a multi piecewise affine expression from a multi-union expression, range factoring of union piecewise multi-affine maps, and evaluation of a single affine expression at an `isl_point`.

The file ends at line 10067, so there is no later code in this source file outside the chunk. The beginning of the first visible function is outside the chunk and is needed to fully understand its setup and error label.

## APIs And Functions

- `isl_multi_union_pw_aff_apply_pw_multi_aff(...)` is only partially visible. The visible tail checks equality between the `mupa` space and the domain of `pma`, handles the zero-dimensional input special case, allocates a result over the range of `pma`, applies each output `isl_pw_aff` of `pma` to a copy of `mupa`, installs each resulting `isl_union_pw_aff`, then frees inputs or jumps to the shared error cleanup.
- `preimage_explicit_domain(...)` is a static helper that rewrites `mupa->u.dom`, the explicit domain of an `isl_multi_union_pw_aff`, through a preimage under an `isl_union_pw_multi_aff`. If the explicit domain is parameter-only, it intersects parameter constraints instead of computing a full union-set preimage.
- `isl_multi_union_pw_aff_pullback_union_pw_multi_aff(...)` is a public API that plugs `upma` into every element of `mupa`. It aligns parameters, copy-on-writes `mupa`, pulls back each contained `isl_union_pw_aff`, and updates an explicit domain through `preimage_explicit_domain` when present.
- `isl_multi_union_pw_aff_extract_multi_pw_aff(...)` is a public API that extracts a same-length `isl_multi_pw_aff` from a multi-union expression for one requested domain space, ignoring parameter differences. Nonmatching union elements become empty through `isl_union_pw_aff_extract_pw_aff`.
- `struct isl_union_pw_multi_aff_un_op_control` is a local callback bundle for unary operations over the base `isl_pw_multi_aff` entries of an `isl_union_pw_multi_aff`.
- `isl_union_pw_multi_aff_un_op_filter_drop_user(...)` and `isl_union_pw_multi_aff_un_op_drop_user(...)` adapt simple callbacks to the `isl_union_pw_multi_aff_transform` callback signatures that include a `void *user`.
- `isl_union_pw_multi_aff_un_op(...)` constructs an `isl_union_pw_multi_aff_transform_control` and delegates the actual traversal/reconstruction to `isl_union_pw_multi_aff_transform`.
- `isl_union_pw_multi_aff_range_factor_domain(...)` and `isl_union_pw_multi_aff_range_factor_range(...)` are public APIs for functions of shape `A -> [B -> C]`; they filter to wrapping ranges and collect either the `A -> B` or `A -> C` factor from each base `isl_pw_multi_aff`.
- `eval_void(...)` is a static evaluation helper for void points. It consumes the affine and point and returns `NaN`.
- `eval(...)` is a static arithmetic helper that evaluates an affine coefficient vector against lifted point coordinates, building a rational `isl_val` from the inner product numerator and the product of affine and point denominators.
- `isl_aff_check_has_domain_space(...)` validates that an affine expression's domain space exactly equals a provided point space.
- `isl_aff_eval(...)` is the public affine evaluation API. It validates space compatibility, returns `NaN` for a void point, lifts the point into the affine local space, evaluates `aff->v`, and consumes both inputs.

## Control Flow

The visible tail of `isl_multi_union_pw_aff_apply_pw_multi_aff` follows the usual isl ownership/error pattern: validate spaces and dimensions, special-case zero-dimensional input, allocate the result, fill each result component in a loop, then free owned inputs. The `error:` label frees both owned inputs and returns `NULL`.

`preimage_explicit_domain` first checks that `mupa` has an explicit domain, then obtains a private copy with `isl_multi_union_pw_aff_cow`. It branches on whether `mupa->u.dom` is parameter-only: parameter domains are updated by intersecting with the parameters of `domain(upma)`, while full domains are replaced by `isl_union_set_preimage_union_pw_multi_aff`.

`isl_multi_union_pw_aff_pullback_union_pw_multi_aff` aligns parameters in both arguments before mutation. It then loops over all set dimensions of `mupa`, gets each `isl_union_pw_aff`, pulls it back through a copy of `upma`, and stores it back into the same slot. After element updates, an explicit domain triggers the separate preimage path.

`isl_multi_union_pw_aff_extract_multi_pw_aff` builds a map space from the requested domain space to the range space of `mupa`, allocates a result `isl_multi_pw_aff`, converts the requested space to a one-output affine space, then iterates over every union expression slot to extract the matching `isl_pw_aff`.

The range-factor APIs are thin control wrappers. They fill a control structure with `isl_pw_multi_aff_range_is_wrapping` plus either `isl_pw_multi_aff_range_factor_domain` or `isl_pw_multi_aff_range_factor_range`, then rely on `isl_union_pw_multi_aff_transform` for traversal, filtering, and result collection.

`isl_aff_eval` has three paths: incompatible spaces or point-query errors go to cleanup and return `NULL`; a void point returns `isl_val_nan`; a normal point is lifted to the affine local space and evaluated through `eval`.

## State And Data Effects

- The chunk mostly manipulates owned isl objects through the library's `__isl_take`, `__isl_give`, and `__isl_keep` ownership conventions.
- `preimage_explicit_domain` mutates the explicit-domain field `mupa->u.dom` after copy-on-write, replacing it with either an intersected parameter set or a preimage union set.
- `isl_multi_union_pw_aff_pullback_union_pw_multi_aff` updates each element of `mupa` in place after copy-on-write by replacing union piecewise affine entries with their pullbacks.
- `isl_multi_union_pw_aff_extract_multi_pw_aff` creates a new `isl_multi_pw_aff`; it does not mutate the kept `mupa`.
- The range-factor wrappers create transformed `isl_union_pw_multi_aff` values and consume the input `upma`.
- `eval` uses temporary `isl_int` values for numerator and denominator, normalizes the resulting `isl_val`, and clears the temporaries before returning.
- `isl_aff_eval` consumes both `aff` and `pnt` on all paths. On non-void points, `pnt` may be replaced by the lifted point returned by `isl_local_space_lift_point`.

## Dependencies

- Earlier code in `isl_aff.c` provides the start of `isl_multi_union_pw_aff_apply_pw_multi_aff`, `mupa_apply_pw_multi_aff_0D`, `isl_multi_union_pw_aff_apply_pw_aff`, `isl_union_pw_aff_pullback_union_pw_multi_aff`, `isl_aff_peek_domain_space`, and many object allocation/access helpers used here.
- The pullback and extraction APIs depend on `isl_multi_union_pw_aff_*`, `isl_union_pw_aff_*`, `isl_union_pw_multi_aff_*`, `isl_union_set_*`, `isl_space_*`, and `isl_multi_pw_aff_*` helpers from isl's affine, union, set, and space layers.
- The range-factor wrappers depend on the transform contract of `isl_union_pw_multi_aff_transform` and `struct isl_union_pw_multi_aff_transform_control`, whose full definition is outside this chunk.
- Affine evaluation depends on point and local-space APIs: `isl_point_peek_space`, `isl_point_is_void`, `isl_point_get_ctx`, `isl_aff_get_domain_local_space`, `isl_local_space_lift_point`, and `isl_point_peek_vec`.
- Numeric evaluation depends on isl integer/vector helpers: `isl_seq_inner_product`, `isl_int_mul`, `isl_val_rat_from_isl_int`, and `isl_val_normalize`.
- Public declarations for the exported APIs are in isl headers such as `include/isl/aff.h`; generated C++ wrapper headers call these functions as well.
- External consumers visible by symbol search include schedule-band and schedule-node code for multi-union pullback, union-map code for extraction, and public C/C++ API users for affine evaluation and range factoring.

## Risks And Invariants

- Space alignment and equality checks are central invariants. The partially visible apply function requires the `mupa` space to match the domain of `pma`; `isl_aff_eval` requires the affine domain space to match the point space exactly.
- The chunk relies on isl's ownership discipline. Every successful path must consume inputs exactly once, while every error path must free partially transformed objects. Reordering calls around `__isl_take` arguments can easily introduce leaks or use-after-free defects.
- `isl_multi_union_pw_aff_pullback_union_pw_multi_aff` calls parameter-alignment helpers before an explicit `!upma` check. This is safe only if the helper/get-space functions preserve isl's normal NULL-tolerant behavior.
- The explicit-domain path reaches into `mupa->u.dom` directly. It must only run after the object is known to have an explicit domain and after copy-on-write has made direct mutation legal.
- `isl_multi_union_pw_aff_has_explicit_domain(mupa)` is used as a truth test before `preimage_explicit_domain`; if it returns an error value, the helper's own explicit-domain check provides the later error cleanup. This subtle behavior depends on negative `isl_bool` values being treated as true in C conditionals.
- The range-factor callbacks assume `control->filter` and `control->fn` are non-NULL in this local use. The struct comment allows a NULL filter in principle, but the wrapper unconditionally calls `control->filter`.
- `eval` assumes the affine vector and lifted point vector are dimensionally compatible and that the denominator product is valid under isl's internal representation. Those representation invariants are established outside this chunk.
- Void-point evaluation deliberately returns `NaN` rather than `NULL`; callers must distinguish semantic NaN from API failure.

## Unresolved Cross-Chunk References

- The declaration, initial parameter alignment, and setup for `isl_multi_union_pw_aff_apply_pw_multi_aff` are above line 9734 and are not fully visible in this chunk.
- The implementation of `mupa_apply_pw_multi_aff_0D` is just before this chunk and determines the zero-dimensional special case behavior reached at line 9747.
- `isl_union_pw_aff_pullback_union_pw_multi_aff` is defined earlier and contains the pairwise matching logic used by the multi-union pullback loop.
- The full definition and traversal semantics of `isl_union_pw_multi_aff_transform` and `struct isl_union_pw_multi_aff_transform_control` are outside the visible range, so this chunk only shows the adapter layer for range factoring.
- The internal definitions of `isl_multi_union_pw_aff`, its union member `u.dom`, and copy-on-write/reference-count rules are not in this chunk.
- The behavior of `isl_local_space_lift_point` and the exact vector layout used by `eval` are external to this range, although the code assumes denominator at element zero and coordinates following it.
