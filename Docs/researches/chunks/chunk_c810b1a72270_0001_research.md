# Chunk Research: chunk_c810b1a72270_0001

Source: `sources/gcc/gcc/fortran/trans-intrinsic.cc`
Line range: 1-8442

## Scope

This chunk covers the first 8442 lines of GCC Fortran intrinsic lowering. It starts with the intrinsic-to-builtin mapping table and reaches the beginning of `gfc_conv_intrinsic_sizeof`; that function is cut off by the chunk boundary. The code translates many Fortran intrinsic function and subroutine calls into GENERIC trees, direct GCC builtins, libgfortran calls, explicit scalarizer loops, or coarray runtime calls.

## APIs and Entry Points

- `gfc_builtin_decl_for_float_kind` returns an appropriate builtin/library decl for a real kind, with special `_Float128` handling through cached map entries.
- `gfc_adjust_builtins` and `gfc_build_intrinsic_lib_fndecls` initialize or decorate intrinsic builtin/library declarations, including quad precision decls and OpenMP `declare simd` attributes from `gfc_vectorized_builtins`.
- `gfc_trans_same_strlen_check` emits optional runtime bounds checks for equal character lengths.
- `gfc_conv_is_contiguous_expr`, `maybe_absent_optional_variable`, `specific_intrinsic_symbol`, and `size_of_string_in_bytes` are visible non-static helpers used outside the local static lowering routines.
- Numerous static `gfc_conv_intrinsic_*` routines lower individual intrinsic families, including conversions, rounding, math, coarray inquiry/communication helpers, bounds/shape/size, reductions, min/max location/value, bit intrinsics, character intrinsics, and numeric model intrinsics.
- Static intrinsic subroutine helpers in this range include `conv_intrinsic_free`, `conv_intrinsic_random_init`, `conv_intrinsic_system_clock`, `conv_intrinsic_split`, `conv_intrinsic_fstat_lstat_stat_sub`, `conv_caf_send_to_remote`, and `conv_caf_sendget`.

## Intrinsic Mapping and Call Construction

The file defines `gfc_intrinsic_map_t`, a GTY-managed record mapping Fortran intrinsic IDs to C/GCC builtin variants for real and complex float, double, long double, and kind-16 types. The map is populated from `mathbuiltins.def` plus libgfortran-only functions such as `erfc_scaled`, `sind`, `cosd`, and `tand`.

The common call path is:

- Count actual arguments with `gfc_intrinsic_argument_list_length`, adding hidden string length arguments for character actuals.
- Convert arguments with `gfc_conv_intrinsic_function_args`, which skips omitted optional arguments, converts character arguments to `(length, pointer)` form, and substitutes null/missing dummy values for absent optional dummy arguments.
- Resolve a builtin/library decl through cached `gfc_intrinsic_map_t` entries, `gfc_get_intrinsic_lib_fndecl`, or generated intrinsic symbols.
- Emit a `build_call_expr_loc` or `build_call_array_loc` into `se->expr`, with argument pre/post blocks merged into `se`.

`gfc_conv_intrinsic_funcall` is the fallback for external libgfortran intrinsic calls. It may synthesize a specific intrinsic symbol, remove absent optional actuals, append BLAS-related hidden arguments for `MATMUL`, and mark scalar non-character `REDUCE` results allocatable so later cleanup can deallocate them.

## Control Flow Patterns

Most scalar intrinsics are direct GENERIC expressions:

- Conversion, `AINT`, `INT`, `IMAGPART`, `CONJG`, `ABS`, `CMPLX`, `MOD`, `DIM`, `SIGN`, `PRESENT`, `DPROD`, `MERGE`, `MERGE_BITS`, `MASKL/MASKR`, and bit comparison/operators are built from `fold_build*` nodes and explicit conversions.
- Floating special cases call builtins like `round`, `trunc`, `fmod`, `copysign`, `frexp`, `scalbn`, `nextafter`, `isfinite`, and `isnan`.
- Several numeric model intrinsics (`EXPONENT`, `FRACTION`, `SPACING`, `RRSPACING`, `SCALE`, `SET_EXPONENT`, `NEAREST`) preserve Fortran NaN/infinity behavior with conditional trees around libm calls.

Array and transformational intrinsics often generate scalarizer loops:

- `ANY`, `ALL`, and `COUNT` build early-exit or counting loops over a walked array expression.
- `SUM`, `PRODUCT`, `PARITY`, `IALL`, `IANY`, `IPARITY`, and `NORM2` share `gfc_conv_intrinsic_arith`, with nested-loop support when the result has rank and scalar/array mask handling.
- `DOT_PRODUCT` walks two arrays, optionally conjugates the first complex operand, and accumulates arithmetic or logical result.
- `MINLOC`/`MAXLOC`, `FINDLOC`, and `MINVAL`/`MAXVAL` have specialized inline scalar cases. They generate one or two loops depending on NaN support, mask shape, rank, BACK handling, and whether the result is scalar or array. Character and many rank-result cases defer to libgfortran calls.

Shape and descriptor inquiry paths use descriptor accessors:

- `RANK`, `IS_CONTIGUOUS`, `LBOUND`, `UBOUND`, `SHAPE`, `LCOBOUND`, `UCOBOUND`, `COSHAPE`, `STRIDE`, `SIZE`, and the start of `SIZEOF` use `gfc_conv_expr_descriptor`, `gfc_conv_descriptor_*`, array specs, class-data references, and scalarizer loop variables.
- Bounds routines validate constant `DIM` at compile time and emit runtime checks under `GFC_RTCHECK_BOUNDS` for dynamic `DIM`.
- `SIZE` has special handling for class array functions, interface-mapping class data, optional `DIM`, and pointer/allocatable runtime checks under `GFC_RTCHECK_POINTER`.

Coarray control flow is substantial:

- `gfc_conv_intrinsic_caf_get`, `conv_caf_send_to_remote`, `conv_caf_sendget`, and `gfc_conv_intrinsic_caf_is_present_remote` lower remote data movement and remote presence checks for `-fcoarray=lib`.
- Helper state is built with `conv_caf_func_index`, `conv_caf_add_call_data`, `conv_shape_to_cst`, and `conv_stat_and_team`.
- `THIS_IMAGE`, `IMAGE_INDEX`, `NUM_IMAGES`, `IMAGE_STATUS`, `TEAM_NUMBER`, cobounds, and coshape are lowered through direct computations for `-fcoarray=single` where possible or libgfortran CAF runtime calls for library coarrays.

Character intrinsic lowering uses string length state heavily:

- Character conversion between kind 1 and kind 4 calls conversion library functions and frees temporaries in `se->post`.
- `CHAR`, `CTIME`, `FDATE`, `TTYNAM`, `LEN`, `LEN_TRIM`, `INDEX`/`SCAN`/`VERIFY`, `ICHAR`, `MIN/MAX` over characters, `SPLIT`, and character `MERGE` manage hidden length arguments and temporary allocation/free behavior.
- `gfc_trans_same_strlen_check` is used where the Fortran intrinsic requires matching character lengths.

## State and Data Dependencies

- `gfc_intrinsic_map` caches decls for multiple kinds and is mutated during intrinsic declaration setup and first-use library decl creation.
- `caf_call_cnt` is a static counter used to create unique saved symbols for coarray remote function indices and call add-data records.
- `gfc_se` objects carry expression results plus `pre` and `post` statement blocks; many routines evaluate subexpressions exactly once with `gfc_evaluate_now` to avoid duplicated side effects.
- Scalarizer state (`gfc_loopinfo`, `gfc_ss`, nested `ss`, `loop.temp_dim`, `loop.reverse`, `loop.from/to/loopvar`) is central for array intrinsic lowering.
- Global options and target flags affect generated code: `gfc_option.rtcheck`, `flag_coarray`, `flag_external_blas`, `flag_blas_matmul_limit`, `flag_signed_zeros`, `flag_sign_zero`, `flag_unsigned`, `HONOR_NANS`, `HONOR_INFINITIES`, and target type sizes.
- The code depends on global builtin and libgfortran decls such as `gfor_fndecl_caf_*`, `gfor_fndecl_string_*`, `gfor_fndecl_system_clock*`, `gfor_fndecl_random_init`, BLAS decls, and GCC builtin decl lookup.

## Notable Semantics and Edge Cases

- `_Float128` and real kind 16 use either q-suffixed or IEC 60559 f128-suffixed library decls rather than ordinary GCC builtins in several paths.
- Character actuals are represented as length plus data pointer; optional absent character arguments can require synthetic length `0`.
- Many bit intrinsics special-case shift counts equal to the bit size because GCC shift expressions require a shift count strictly smaller than the type width.
- `LEADZ`, `TRAILZ`, `POPCNT`, and `POPPAR` split arguments wider than `long long` and guard builtin calls for zero where needed.
- `MODULO` for real values uses `fmod` plus sign correction and signed-zero handling via `copysign`.
- `MINLOC`/`MAXLOC` and `MINVAL`/`MAXVAL` carefully handle NaNs, infinities, empty arrays, scalar masks, array masks, optional masks, and `BACK`.
- `IS_CONTIGUOUS` has a separate assumed-rank library call path and an additional pointer span-vs-element-size check for non-`CONTIGUOUS` pointers.
- `OUT_OF_RANGE` implements cross-kind integer, unsigned, and real range checks, including optional `ROUND` for real-to-integer/unsigned molds and NaN/infinity behavior.
- `SYSTEM_CLOCK` contains a suspicious-looking `least <= 2` branch that computes address expressions but does not emit a runtime call in this chunk; that may be intentional for unsupported tiny kinds or may need confirmation elsewhere/tests.

## Risks

- The code mutates frontend expression actual lists in places (`specific_intrinsic_symbol`, `MINLOC`/`MAXLOC`, `FINDLOC`, character min/maxval cases). Incorrect sharing assumptions can affect later lowering if copied expressions are not used where needed.
- Optional dummy handling is subtle, especially for character actuals, masks, `BACK`, `DIM`, `SIZE`, and `STATUS`. Missing a presence check can turn absent optional arguments into invalid loads.
- Scalarizer offset restoration for two-loop min/max reductions relies on `loop.temp_dim`, special `gfc_mark_ss_chain_used` flags, and loop boundary regeneration. This is fragile around nested loops and rank-result variants.
- Runtime checks depend on the right statement block. Checks emitted into a local `argse.pre` or alternate block must be merged into `se->pre` correctly, or diagnostics can be dropped.
- CAF helpers create saved symbols using a file-global counter and namespace lookup. Name uniqueness and namespace selection are critical for generated remote-call helper state.
- Floating semantics vary with `HONOR_NANS`, `HONOR_INFINITIES`, signed-zero flags, and target modes. Seemingly simpler replacements with `MIN_EXPR`, `MAX_EXPR`, shifts, or libm calls can change standards-visible behavior.
- Many routines assume validated frontend shapes/kinds/ranks and use `gcc_assert`/`gcc_unreachable`; earlier resolution bugs can become ICEs here.

## Dependencies

This chunk depends heavily on GCC tree building and folding APIs from `tree.h`, `fold-const.h`, `internal-fn.h`, and type/layout helpers. It also depends on gfortran frontend structures and lowering helpers from `gfortran.h`, `trans.h`, `trans-types.h`, `trans-array.h`, `trans-const.h`, `arith.h`, `dependency.h`, `realmpfr.h`, and generated `mathbuiltins.def`.

Important external helper families include:

- expression conversion: `gfc_conv_expr`, `gfc_conv_expr_val`, `gfc_conv_expr_reference`, `gfc_conv_expr_descriptor`, `gfc_conv_expr_type`, `gfc_conv_string_parameter`;
- descriptor and array operations: `gfc_conv_descriptor_*`, `gfc_tree_array_size`, `gfc_walk_expr`, `gfc_conv_loop_setup`, `gfc_trans_scalarizing_loops`;
- runtime and allocation helpers: `gfc_trans_runtime_check`, `gfc_call_free`, `gfc_deallocate_with_status`, `gfc_trans_create_temp_array`;
- type/kind constants: `gfc_real_kinds`, `gfc_integer_kinds`, `gfc_unsigned_kinds`, `gfc_character_kinds`, `gfc_typenode_for_spec`;
- coarray helpers: `gfc_get_tree_for_caf_expr`, `gfc_caf_get_image_index`, `gfc_get_caf_token_offset`, CAF libgfortran decls.

## Unresolved Cross-Chunk References

- The chunk ends inside `gfc_conv_intrinsic_sizeof`; the remaining class/scalar/array byte-size computation, final multiplication by element count, and return conversion are in the next chunk.
- The main dispatcher `gfc_conv_intrinsic_function` starts after this range, so this report does not map every helper to its `GFC_ISYM_*` dispatch case.
- Intrinsic subroutine dispatch through `gfc_conv_intrinsic_subroutine` and later subroutine helpers are outside this chunk.
- Later walking helpers such as `gfc_inline_intrinsic_function_p`, `gfc_is_intrinsic_libcall`, `gfc_walk_intrinsic_function`, and code for `STORAGE_SIZE`, `TRANSFER`, allocation/pointer inquiries, IEEE functions, and `MVBITS` are outside this range.
- Generated declarations from `gt-fortran-trans-intrinsic.h` are included at file end, outside the requested range.
