# Chunk Research: chunk_1ebf9308cbae_0004

Source path: `sources/llvm-project/polly/lib/External/isl/include/isl/cpp.h`  
Line range: 24699-30890

## Scope

This chunk covers the end of the generated `isl::set` wrapper, complete implementations for several generated C++ RAII wrappers (`set_list`, `space`, `union_access_info`, `union_flow`, `union_map`, `union_pw_aff`, `union_pw_aff_list`, `union_pw_multi_aff`, `union_set`, `union_set_list`, `val`, `val_list`), and the closing `} // namespace isl` plus `#endif /* ISL_CPP */`. The chunk starts mid-`set` implementation and ends at the end of the header.

## APIs Covered

- `isl::set` tail methods:
  - `unshifted_simple_hull`, `unwrap`, `upper_bound(multi_pw_aff)`, `upper_bound(multi_val)`, `wrapped_reverse`, and `operator<<`.
  - These return `isl::basic_set`, `isl::map`, or `isl::set` wrappers after calling the corresponding `isl_set_*` C API.

- `isl::set_list`:
  - RAII basics: `manage`, `manage_copy`, constructors from raw pointer, empty, copy, `ctx`/capacity, single `set`, string; copy-swap assignment; destructor; `copy`, `get`, `release`, `is_null`, `ctx`.
  - List operations: `add`, `at`/`get_at`, `clear`, `concat`, `drop`, `foreach`, `foreach_scc`, `insert`, `set_at`, `size`, `operator<<`.

- `isl::space`:
  - RAII basics plus string constructor.
  - Tuple/parameter manipulation: `add_named_tuple`, `add_param`, `add_unnamed_tuple`, `drop_all_params`, `set_domain_tuple`, `set_range_tuple`.
  - Domain/range transformation: `curry`, `uncurry`, `domain`, `range`, `reverse`, `domain_reverse`, `range_reverse`, `wrap`, `unwrap`, `wrapped_reverse`, `map_from_set`, `product`.
  - Derived affine/map/set construction: `domain_map_multi_aff`, `domain_map_pw_multi_aff`, `range_map_multi_aff`, `range_map_pw_multi_aff`, identity/zero multi-affine and value factories, `param_aff_on_domain`, `universe_map`, `universe_set`, static `unit`.
  - Queries: tuple IDs, tuple ID existence, equality, wrapping.

- `isl::union_access_info` and `isl::union_flow`:
  - `union_access_info` wraps dependence-flow setup over `isl_union_access_info`: construction from sink `union_map`, `set_kill`, `set_may_source`, `set_must_source`, `set_schedule`, `set_schedule_map`, `compute_flow`, and stream output.
  - `union_flow` exposes flow result maps: `full_may_dependence`, `full_must_dependence`, `may_dependence`, `may_no_source`, `must_dependence`, `must_no_source`, with `get_*` aliases and output.

- `isl::union_map`:
  - RAII basics and constructors from `basic_map`, `map`, or string.
  - Transformations: `affine_hull`, `coalesce`, `compute_divs`, `curry`, `uncurry`, `detect_equalities`, `drop_unused_params`, `lexmax`, `lexmin`, `polyhedral_hull`, `reverse`, `universe`, `zip`.
  - Composition/product/factoring: `apply_domain`, `apply_range`, domain/range factor/product/reverse/map helpers, `product`, `range_product`, `domain_product`, factor intersection variants.
  - Conversion/extraction: `as_map`, `as_multi_union_pw_aff`, `as_union_pw_multi_aff`, `bind_range`, `deltas`, `domain`, `range`, `wrap`, `space`, `map_list`, `extract_map`, static `from*` and `empty`.
  - Set-like operations: `gist`, `gist_domain`, `gist_params`, `gist_range`, `intersect`, domain/range intersections, `subtract`, `subtract_domain`, `subtract_range`, `unite`.
  - Queries/iteration: `every_map`, `foreach_map`, `is_bijective`, `is_disjoint`, `is_empty`, `is_equal`, `is_injective`, `is_single_valued`, subset checks, `isa_map`.
  - Preimage/projection: domain/range preimages over `multi_aff`, `multi_pw_aff`, `pw_multi_aff`, and `union_pw_multi_aff`; project all or selected parameters.

- `isl::union_pw_aff`:
  - RAII basics and constructors from `aff`, `pw_aff`, or string.
  - Direct C API methods include `add(union_pw_aff)`, `bind(id)`, `coalesce`, `domain`, `drop_unused_params`, `gist`, domain intersections, parameter intersection, `plain_is_equal(union_pw_aff)`, `pullback`, `space`, `sub(union_pw_aff)`, domain subtraction, `to_list`, and `union_add(union_pw_aff)`.
  - Many overloads delegate by temporarily promoting to `isl::multi_union_pw_aff` or `isl::union_pw_multi_aff`, including arithmetic with `aff`/`pw_aff`, `apply`, conversions, tuple binding, range products, tuple ID access/mutation, scaling, `size`, and equality helpers.

- `isl::union_pw_aff_list`:
  - Same generated list wrapper shape as `set_list`, specialized for `isl_union_pw_aff_list`.
  - Supports allocation, construction from element/string, mutation-like list operations, iteration, SCC traversal, size, and output.

- `isl::union_pw_multi_aff`:
  - RAII basics and constructors from `multi_aff`, `pw_multi_aff`, `union_pw_aff`, or string.
  - Operations: `add`, `apply`, conversions to `multi_union_pw_aff`, `pw_multi_aff`, `union_map`; `coalesce`, `domain`, `drop_unused_params`, static `empty`, `extract_pw_multi_aff`, `flat_range_product`, `gist`, domain/parameter intersections, local/shape queries, equality, wrapped-domain preimage, pullback, `pw_multi_aff_list`, range factoring/product, `space`, `sub`, domain subtraction, `union_add`, and output.

- `isl::union_set`:
  - RAII basics and constructors from `basic_set`, `point`, `set`, or string.
  - Set transformations: `affine_hull`, `apply`, `coalesce`, `compute_divs`, `detect_equalities`, `drop_unused_params`, static `empty`, `gist`, `gist_params`, `identity`, `intersect`, `intersect_params`, `lexmax`, `lexmin`, `polyhedral_hull`, preimages, parameter projection, `subtract`, `unite`, `universe`, `unwrap`.
  - Conversion/extraction/iteration: `as_set`, `every_set`, `extract_set`, `foreach_point`, `foreach_set`, `params`, `sample_point`, `set_list`, `space`, `to_list`, output.
  - Queries: disjointness, emptiness, equality, subset checks, `isa_set`.

- `isl::union_set_list`:
  - Same list wrapper pattern for `isl_union_set_list`, including allocation/string/element constructors, list operations, iteration/SCC traversal, size, and output.

- `isl::val`:
  - RAII basics and constructors from `long` or string.
  - Arithmetic and numeric transforms: `abs`, `add`, `ceil`, `div`, `floor`, `gcd`, `inv`, `max`, `min`, `mod`, `mul`, `neg`, `pow2`, `sub`, `trunc`.
  - Static constants/factories: `infty`, `nan`, `neginfty`, `negone`, `one`, `zero`.
  - Comparisons and predicates: `abs_eq`, `cmp_si`, `eq`, `ge`, `gt`, `is_divisible_by`, `is_infty`, `is_int`, `is_nan`, `is_neg`, `is_neginfty`, `is_negone`, `is_nonneg`, `is_nonpos`, `is_one`, `is_pos`, `is_rat`, `is_zero`, `le`, `lt`, `ne`, `sgn`.
  - Accessors/conversions: `den_si`/`get_den_si`, `num_si`/`get_num_si`, `to_list`, output.
  - Most binary operations have `long` overloads that construct temporary `isl::val(ctx(), value)`.

- `isl::val_list`:
  - Same generated list wrapper shape for `isl_val_list`.
  - Provides allocation/string/element constructors, `long` overloads for `add`, `insert`, and `set_at`, iteration/SCC traversal, size, and output.

## Control Flow and Error Handling

- The dominant control-flow pattern is:
  - Validate wrapper inputs for null raw pointers with `if (!ptr || arg.is_null()) exception::throw_invalid("NULL input", __FILE__, __LINE__)`.
  - Save the isl context, usually through `ctx()` or `*_get_ctx`.
  - Create `options_scoped_set_on_error saved_on_error(saved_ctx, exception::on_error)` to make isl C errors route into the C++ exception scheme.
  - Call the corresponding isl C API with `copy()`, `get()`, or `release()` depending on C ownership annotations.
  - Check returned pointers or negative `isl_bool`/`isl_stat`/integer sentinel values and call `exception::throw_last_error(saved_ctx)` on failure.
  - Wrap successful `__isl_give` results with `manage(res)`.

- Constructors from owning wrapper arguments consume the input with `release()` after deriving `saved_ctx` from the argument. Constructors from `ctx` consume the `isl::ctx` wrapper via `ctx.release()` but keep `saved_ctx` as a context handle for error reporting.

- Copy construction checks the source for null, derives context from the source raw pointer, calls `copy()`, and throws the last isl error if the copy fails.

- Assignment uses pass-by-value plus `std::swap(this->ptr, obj.ptr)`, relying on the temporary destructor to free the old pointer.

- Destructors check `if (ptr)` before calling the matching `isl_*_free`.

- Stream operators convert the wrapped object to an isl-allocated string with `isl_*_to_str`, write it to `std::ostream`, then release it with `free(str)`.

- Callback-based methods (`foreach`, `foreach_scc`, `every_map`, `every_set`, `foreach_point`, `foreach_set`) build local data structs holding `std::function` and `std::exception_ptr`. Lambda callbacks catch C++ exceptions through `ISL_CPP_TRY`/`ISL_CPP_CATCH_ALL`, stash the exception pointer, return an isl error code, and rethrow on the C++ side before checking the isl result.

## State and Ownership

- Each wrapper owns a single raw isl pointer field named `ptr`. `is_null()` is a simple `ptr == nullptr` check.

- `copy()` returns a new isl reference using the matching `isl_*_copy` function. It does not validate `ptr`; public callers generally validate before reaching it, but external direct calls to `copy()` on a null wrapper would pass null into the C API.

- `get()` exposes a borrowed raw pointer. It does not validate null.

- `release()` transfers ownership out of the wrapper and resets the wrapper to null. Many methods consume argument wrappers with `release()` because the underlying C API takes ownership.

- Operations are logically immutable at the C++ wrapper layer: most instance methods are `const`, call `copy()` for `this`, and return a new wrapper. Arguments passed by value may be consumed.

- List `foreach` callbacks receive managed ownership of callback arguments where the C callback signature provides an owned pointer; SCC and predicate callbacks often use `manage_copy` because the C callback provides borrowed elements.

## Dependencies

- C isl APIs for all wrapped types: `isl_set_*`, `isl_set_list_*`, `isl_space_*`, `isl_union_access_info_*`, `isl_union_flow_*`, `isl_union_map_*`, `isl_union_pw_aff_*`, `isl_union_pw_aff_list_*`, `isl_union_pw_multi_aff_*`, `isl_union_set_*`, `isl_union_set_list_*`, `isl_val_*`, and `isl_val_list_*`.

- Internal C++ wrapper infrastructure from earlier in `cpp.h`:
  - `isl::ctx`, `exception::throw_invalid`, `exception::throw_last_error`, `exception::on_error`, `options_scoped_set_on_error`.
  - `manage` and `manage_copy` overloads for all cross-referenced wrappers, including types defined outside this chunk such as `basic_set`, `basic_map`, `map`, `map_list`, `point`, `aff`, `aff_list`, `pw_aff`, `pw_aff_list`, `multi_aff`, `multi_id`, `multi_val`, `multi_pw_aff`, `multi_union_pw_aff`, `pw_multi_aff`, `pw_multi_aff_list`, `schedule`, `set`, and `id`/`id_list`.
  - `ISL_CPP_TRY` and `ISL_CPP_CATCH_ALL` callback exception bridge macros.

- Standard C++/C library pieces visible in use: `std::swap`, `std::ostream`, `std::string`, `std::function`, `std::exception_ptr`, `std::current_exception`, `std::rethrow_exception`, and `free`.

## Risks and Edge Cases

- Null checks are applied in public methods, but low-level accessors `copy()`, `get()`, `release()`, and `ctx()` do not guard against null. Calling them directly on default-constructed wrappers can pass null to isl C helpers or dereference through C APIs.

- Several methods derive `saved_ctx` from `this->ctx()` while consuming a second wrapper from a potentially different isl context. The underlying isl C API likely enforces context compatibility; this chunk does not perform explicit same-context validation before `release()`.

- By-value arguments are consumed with `release()` only after null validation and after `saved_ctx` is established. If the C API fails after consuming an argument, the wrapper no longer owns that argument; this follows isl ownership semantics but is important for callers expecting value-like behavior from passed objects.

- `operator<<` uses `free(str)` for strings returned from isl. This assumes all `isl_*_to_str` functions allocate with a compatible allocator, consistent with isl conventions.

- Methods returning `bool` from `isl_bool` use `if (res < 0) throw` and then `return res;`. This maps `isl_bool_false` to `false` and `isl_bool_true` to `true`, relying on the conventional integer values.

- Some numeric accessors (`val::cmp_si`, `den_si`, `num_si`, `sgn`) return C API integer results without checking an error sentinel. If the underlying C API can signal failure via a valid-looking numeric return, that is not surfaced here.

- Callback wrappers preserve C++ exceptions from user functions, but only one `exception_ptr` is stored. If both the relation callback and component callback in `foreach_scc` fail, only the first checked exception is rethrown.

- Callback ownership differs by API: plain `foreach` lambdas often wrap callback objects with `manage(arg_0)`, while predicate/SCC comparison lambdas use `manage_copy`. Incorrect assumptions about the C callback ownership contract would cause leaks or double frees, so this generated pattern depends on accurate isl annotations.

- `union_pw_aff` delegates many operations through temporary `multi_union_pw_aff` or `union_pw_multi_aff` wrappers. Behavior and performance of those methods depends on conversion constructors and delegated implementations outside or later in this chunk.

- The chunk ends the header, so any missing declarations, macros, includes, namespace opening, and earlier wrapper implementations are outside this chunk. Build correctness depends on those earlier sections matching these out-of-line implementations.

## Unresolved Cross-Chunk References

- The chunk begins in the middle of `isl::set`; earlier `set` constructors, member declarations, and most `set` methods are in prior chunks.

- Class declarations for all implemented methods are outside this line range. This chunk assumes declarations in the earlier generated header body exactly match these definitions and overload sets.

- Core support infrastructure (`ctx`, exception classes, scoped option setter, macros, annotations such as `__isl_take`/`__isl_keep`/`__isl_give`) is defined outside the chunk.

- Cross-wrapper conversion and delegation targets for `union_pw_aff` depend on `multi_union_pw_aff` and `union_pw_multi_aff` constructors/methods. `union_pw_multi_aff` is partly implemented in this chunk, while `multi_union_pw_aff` appears to be implemented earlier.

- The C isl function contracts are external to this generated C++ header. Semantics for operations such as flow computation, map composition, set hulls, preimages, tuple wrapping, and val special values are delegated entirely to the linked isl C library.
