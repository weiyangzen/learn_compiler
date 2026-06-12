# Research: sources/gcc/gcc/fortran/trans-intrinsic.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c810b1a72270_0001: lines 1-8442
- chunk_51ca12ec956a_0002: lines 8443-13591

## Synthesized Findings

### chunk_c810b1a72270_0001 lines 1-8442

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


### chunk_51ca12ec956a_0002 lines 8443-13591

# Chunk Research: chunk_51ca12ec956a_0002

Source path: `sources/gcc/gcc/fortran/trans-intrinsic.cc`
Line range: 8443-13591

## Overview

This chunk is the tail and dispatch half of GCC Fortran intrinsic lowering. It starts inside the end of `gfc_conv_intrinsic_sizeof`, then defines lowerers for `STORAGE_SIZE`, string comparison and adjustment, `TRANSFER`, allocation/pointer association predicates, selected-kind queries, string-producing intrinsics, ISO C binding functions and subroutines, IEEE arithmetic intrinsics, the main intrinsic function dispatcher, scalarization walkers for inline intrinsics, array-libcall classification, coarray collectives, atomic intrinsics, `EVENT_QUERY`, `MVBITS`, `MOVE_ALLOC`, and the main intrinsic subroutine dispatcher.

The code primarily converts Fortran intrinsic calls represented as `gfc_expr` or `gfc_code` into GCC `tree` expressions/statements. It uses `gfc_se` objects to accumulate generated expression trees plus `pre`/`post` statement blocks, and it depends heavily on descriptor helpers, class/vtab helpers, libgfortran function declarations, GCC builtins, and coarray runtime entry points.

The requested range reaches end-of-file and includes `#include "gt-fortran-trans-intrinsic.h"`.

## APIs

Visible externally callable or non-static APIs in this chunk:

- `gfc_save_fp_state(stmtblock_t *block)`: emits a call to `gfor_fndecl_ieee_procedure_entry`, returning an address to a local floating-point state buffer.
- `gfc_restore_fp_state(stmtblock_t *block, tree fpstate)`: emits a call to `gfor_fndecl_ieee_procedure_exit`.
- `gfc_conv_ieee_arithmetic_function(gfc_se *se, gfc_expr *expr)`: recognizes selected IEEE arithmetic module names and inlines them through GCC builtins or custom trees; returns `false` when the caller should fall back to a library call.
- `gfc_conv_intrinsic_function(gfc_se *se, gfc_expr *expr)`: the central intrinsic function dispatcher for scalar, elemental, inline array, coarray, ISO C binding, IEEE, string, bit, numeric, and fallback libcall cases.
- `gfc_add_intrinsic_ss_code(gfc_loopinfo *loop, gfc_ss *ss)`: validates intrinsic scalarization setup for bound-like intrinsics; currently emits no code.
- `gfc_inline_intrinsic_function_p(gfc_expr *expr)`: policy predicate deciding whether `SUM`, `PRODUCT`, `TRANSPOSE`, `MINLOC`, and `MAXLOC` can be inlined.
- `gfc_is_intrinsic_libcall(gfc_expr *expr)`: classifies rank-positive intrinsics as array library calls, distinguishing whether absent optional arguments are ignored or passed.
- `gfc_walk_intrinsic_function(gfc_ss *ss, gfc_expr *expr, gfc_intrinsic_sym *isym)`: builds scalarization state for elemental, inline, libcall, bound-like, `TRANSFER`, and `CAF_GET` intrinsic expressions.
- `gfc_conv_intrinsic_mvbits(gfc_se *se, gfc_actual_arglist *actual_args, gfc_loopinfo *loop)`: special statement lowerer for `MVBITS`, exported for `trans-stmt.cc` dependency-sensitive handling.
- `gfc_conv_intrinsic_subroutine(gfc_code *code)`: the central intrinsic subroutine dispatcher.
- `extern void gfc_trans_sync_stat(...)`: declaration imported from `trans-stmt.cc` for `MOVE_ALLOC` status/error-message handling.

Important static lowerers and helpers defined in this range include:

- Size and storage: tail of `gfc_conv_intrinsic_sizeof`, `gfc_conv_intrinsic_storage_size`.
- String helpers: `gfc_conv_intrinsic_strcmp`, `gfc_conv_intrinsic_adjust`, `gfc_conv_intrinsic_trim`, `gfc_conv_intrinsic_repeat`, and specialized `conv_trim`.
- `TRANSFER`: `gfc_conv_intrinsic_transfer`, handling scalar, array, character, class, polymorphic, contiguous, and packed-source cases.
- Allocation/pointer/type predicates: `gfc_conv_allocated`, `gfc_conv_associated`, `gfc_conv_same_type_as`.
- Kind and command/system helpers: `gfc_conv_intrinsic_sc_kind`, `gfc_conv_intrinsic_si_kind`, `gfc_conv_intrinsic_sl_kind`, `gfc_conv_intrinsic_sr_kind`, `gfc_conv_intrinsic_iargc`, `conv_intrinsic_kill`, `conv_intrinsic_kill_sub`, `gfc_conv_intrinsic_loc`, `gfc_conv_intrinsic_malloc`.
- ISO C binding: `conv_isocbinding_function` for `C_LOC`, `C_FUNLOC`, `C_ASSOCIATED`, `F_C_STRING`; `conv_isocbinding_subroutine` for `C_F_POINTER` and `C_F_PROCPOINTER`.
- IEEE helpers: `conv_ieee_function_args`, `conv_intrinsic_ieee_builtin`, `conv_intrinsic_ieee_signbit`, `conv_intrinsic_ieee_is_normal`, `conv_intrinsic_ieee_is_negative`, `conv_intrinsic_ieee_logb_rint`, `conv_intrinsic_ieee_rem`, `conv_intrinsic_ieee_next_after`, `conv_intrinsic_ieee_scalb`, `conv_intrinsic_ieee_copy_sign`, `conv_intrinsic_ieee_class`, `conv_intrinsic_ieee_value`, `conv_intrinsic_ieee_fma`, `conv_intrinsic_ieee_minmax`, `conv_intrinsic_ieee_comparison`.
- Inline scalarization walkers: `walk_inline_intrinsic_transpose`, `nest_loop_dimension`, `walk_inline_intrinsic_arith`, `walk_inline_intrinsic_minmaxloc`, `walk_inline_intrinsic_function`, `gfc_walk_intrinsic_bound`, `gfc_walk_intrinsic_libfunc`.
- Coarray/subroutine lowering: `conv_co_collective`, `conv_intrinsic_atomic_op`, `conv_intrinsic_atomic_ref`, `conv_intrinsic_atomic_cas`, `conv_intrinsic_event_query`, `conv_intrinsic_move_alloc`.

## Control Flow

The chunk begins mid-control-flow in `gfc_conv_intrinsic_sizeof`. The visible tail selects class vtab size, character byte length, scalar element type size, or array element type size, then multiplies by descriptor extents. Deferred-rank arrays use a generated `LOOP_EXPR` over descriptor rank; fixed-rank arrays use a compile-time `for` loop over dimensions.

`gfc_conv_intrinsic_storage_size` branches on scalar versus array and class versus non-class argument. Class values add vptr/size components or inspect descriptor vtabs, then multiply byte size by `BITS_PER_UNIT`. Unlimited polymorphic values call `gfc_resize_class_size_with_len`.

`gfc_conv_intrinsic_transfer` has the most complex local flow. It first computes `source` and `source_bytes`, repacking non-contiguous array sources through `gfor_fndecl_in_pack` and scheduling conditional cleanup in `se->post`. It then computes mold type and destination element byte length, optionally reads the `SIZE` argument, and splits into array result or scalar result paths. Array results adjust the scalarization loop bounds, create a temporary descriptor, and emit `memcpy` of `min(size_bytes, source_bytes)`. Scalar character results either point directly into source storage or allocate/copy/free a temporary. Scalar non-character results create a result variable, allocate class data when needed, copy bytes, and set class vptr metadata.

`gfc_conv_allocated`, `gfc_conv_associated`, and `gfc_conv_same_type_as` are inline predicate lowerers. They inspect descriptor data pointers, scalar addresses, procedure pointers, class `_data`, class vptr hashes, optional targets, zero-length arrays, and zero-length character pointers before converting the logical result to the requested Fortran type.

The selected-kind and string-producing functions are mostly straight-line calls into libgfortran declarations. `REPEAT` emits runtime checks for negative and too-large `NCOPIES`, creates a destination string, and generates a counted `LOOP_EXPR` with `memmove`. `TRIM` and `F_C_STRING` allocate/free temporary string storage through `pre`/`post` blocks.

`conv_isocbinding_function` dispatches on intrinsic id. `C_LOC` and `C_FUNLOC` return evaluated `void *` expressions. `C_ASSOCIATED` emits one- or two-argument pointer tests. `F_C_STRING` lowers either `trim(string)//c_null_char` or `string//c_null_char`, with a runtime conditional when optional `asis` is present.

`conv_isocbinding_subroutine` first handles scalar/procedure pointer assignment directly. For array `C_F_POINTER`, it gets the Fortran pointer descriptor, sets span/data/dtype, scalarizes over the `SHAPE` and optional `LOWER` arrays, sets lower bounds, upper bounds, strides, and final offset.

IEEE lowering is a name-prefix dispatcher. Simple predicates call GCC builtins. Stateful functions such as `IEEE_LOGB`, `IEEE_RINT`, `IEEE_REM`, and `IEEE_NEXT_AFTER` save and restore FP state around builtin calls. `IEEE_CLASS` constructs an `IEEE_CLASS_TYPE` record from `fpclassify`, `issignaling`, and signbit checks. `IEEE_VALUE` emits a `SWITCH_EXPR` over the class enum to synthesize NaNs, infinities, normals, denormals, and signed zero. Min/max magnitude variants manually build nested conditionals because there is no direct GCC builtin.

`gfc_conv_intrinsic_function` first handles rank-positive array libcalls, including special cases for `FINDLOC`, `MINLOC`, `MAXLOC`, and generics with optional character arguments. It then switches over `expr->value.function.isym->id`, routing recognized intrinsics to inline helpers, coarray helpers, ISO C binding helpers, array reduction helpers from earlier chunks, or `gfc_conv_intrinsic_funcall`/`gfc_conv_intrinsic_lib_function` fallback. `TRANSFER` can either reuse an existing temporary array reference or invoke `gfc_conv_intrinsic_transfer`.

The inline scalarization walkers transform `gfc_ss` chains before later scalarization. `TRANSPOSE` swaps dimensions. `SUM`/`PRODUCT` and `MINLOC`/`MAXLOC` hide the reduction/search dimension by moving it into a nested loop chain. Optional mask/back arguments are marked as reference/null-capable when needed.

Coarray subroutine flow depends strongly on `flag_coarray`. `conv_co_collective` returns early for single-image mode after setting `STAT` to zero, otherwise builds scalar or descriptor arguments, status/error-message pointers, image index, and one of the coarray collective runtime calls. `CO_BROADCAST` of derived types with allocatable components delegates to `gfc_bcast_alloc_comp`.

Atomic lowerers first unwrap `CAF_GET` expressions back to the underlying coarray expression. In libcoarray mode they compute token/offset/image index and call `gfor_fndecl_caf_atomic_*` runtime functions, with temporary addressable storage for constants/scalars where required. In non-lib mode they choose size-specific GCC atomic builtins by adding an offset based on `TYPE_SIZE_UNIT` and use relaxed memory order.

`conv_intrinsic_event_query` either calls the coarray runtime after validating `EVENT_TYPE`, computing an array element index, and adapting `COUNT`/`STAT` kinds, or in non-lib mode reads the event count directly and sets `STAT` to zero.

`gfc_conv_intrinsic_mvbits` converts five arguments, optionally sharing a scalarization loop. With bit runtime checking enabled it emits range checks for `FROMPOS`, `LEN`, `TOPOS`, and upper-bound checks for `FROMPOS+LEN` and `TOPOS+LEN`. It then constructs masks and returns a `MODIFY_EXPR` assigning `TO = oldbits | newbits`.

`conv_intrinsic_move_alloc` parses optional `STAT`/`ERRMSG`, deallocates `TO`, transfers scalar pointers or array descriptors from `FROM` to `TO`, clears `FROM`, updates class vptr/len metadata, handles deferred character lengths, and inserts coarray sync/deallocation behavior when needed.

`gfc_conv_intrinsic_subroutine` switches over `code->resolved_isym->id` and routes intrinsic statements to the appropriate static lowerer. `MVBITS` deliberately returns `NULL_TREE` here because it is handled specially via `gfc_conv_intrinsic_mvbits`.

## State

Primary mutable state is carried in `gfc_se` instances:

- `se->expr` receives the final GCC tree expression or descriptor.
- `se->pre` and `se->post` collect setup and cleanup statements.
- `se->string_length`, `se->ss`, `se->loop`, and flags such as `want_pointer`, `descriptor_only`, `force_tmp`, `force_no_tmp`, and `want_coarray` steer lowering.
- Temporary variables are created with `gfc_create_var`, evaluated once with `gfc_evaluate_now`, and used to avoid duplicated side effects.

Descriptor state is frequently read or written through helpers such as `gfc_conv_descriptor_data_get`, `gfc_conv_descriptor_lbound_get`, `gfc_conv_descriptor_ubound_get`, `gfc_conv_descriptor_stride_get`, `gfc_conv_descriptor_span_set`, `gfc_conv_descriptor_data_set`, `gfc_conv_descriptor_dtype`, `gfc_conv_descriptor_offset_set`, and coarray token accessors.

Class and unlimited polymorphic state is represented through class containers, `_data`, `_vptr`, vtab size, vtab hash, and `_len` components. Several paths mutate expression trees by adding components or array refs (`gfc_add_data_component`, `gfc_add_vptr_component`, `gfc_add_hash_component`, `gfc_add_size_component`, `gfc_add_class_array_ref`).

Memory ownership appears in generated code, not C++ host allocations. `TRANSFER`, `TRIM`, `F_C_STRING`, and non-contiguous source packing schedule generated `free` calls in post blocks. `MOVE_ALLOC` moves ownership by copying pointers/descriptors and nulling the source data pointer, and for coarrays also clears the source token.

Global/ambient compiler state used here includes `flag_coarray`, `gfc_option.rtcheck`, `warn_array_temporaries`, `optimize_size`, `flag_inline_intrinsics`, intrinsic ids, Fortran type/kind tables, and libgfortran function declaration globals such as `gfor_fndecl_*`.

## Dependencies

This chunk depends on earlier definitions in the same file for many helper lowerers referenced by the dispatcher, including numeric, bit, bound, coarray-get, min/max, array reduction, `FSTAT`/`STAT`, `RANDOM_INIT`, `SYSTEM_CLOCK`, and `SPLIT` helpers. The start of `gfc_conv_intrinsic_sizeof` is also outside this chunk.

It depends on GCC middle-end tree construction APIs: `fold_build*`, `build_call_expr*`, `build_call_array_loc`, `builtin_decl_explicit`, `builtin_decl_for_precision`, `build_real`, `build_constructor_single`, `build_case_label`, `SWITCH_EXPR`, `LOOP_EXPR`, `COND_EXPR`, `MODIFY_EXPR`, pointer conversions, and builtin ids for math, memory, malloc, and atomics.

It depends on Fortran front-end translation APIs for expression conversion, scalarization, descriptors, class metadata, coarrays, runtime checks, allocation/deallocation, character temporaries, and procedure attributes. Representative dependencies are `gfc_conv_expr`, `gfc_conv_expr_reference`, `gfc_conv_expr_descriptor`, `gfc_conv_array_parameter`, `gfc_conv_scalar_to_descriptor`, `gfc_walk_expr`, `gfc_conv_loop_setup`, `gfc_trans_scalarizing_loops`, `gfc_get_caf_token_offset`, `gfc_deallocate_with_status`, and `gfc_trans_runtime_check`.

Runtime dependencies include libgfortran string routines, selected-kind routines, system routines, coarray collective routines, coarray atomic routines, event query, and IEEE procedure-entry/exit routines. The generated code also calls C builtins such as `memcpy`, `memmove`, `malloc`, `free`, `fma`, `fmin`, `fmax`, `remainder`, `nextafter`, `scalbn`, `copysign`, `isnan`, `issignaling`, and atomic builtins.

The ISO C binding paths depend on semantic constraints established before lowering: valid `C_LOC`/`C_FUNLOC` arguments, compatible pointer ranks and shape/lower arrays, and procedure pointer/dummy attributes.

The coarray paths depend on mode-specific invariants: `GFC_FCOARRAY_SINGLE` allows early local behavior, while `GFC_FCOARRAY_LIB` requires tokens, offsets, image indices, runtime calls, and sometimes coindexed expression unwrapping from synthetic `CAF_GET` calls.

## Risks

- The chunk starts inside `gfc_conv_intrinsic_sizeof`; locals, initial argument conversion, and earlier branches are only visible in the previous chunk. Any merged understanding of `SIZEOF` must include the preceding range.
- Many paths rely on frontend resolution guarantees and use `gcc_assert`/`gcc_unreachable` for unsupported shapes, kinds, or types. If a new intrinsic form reaches these lowerers without matching assumptions, the compiler can ICE rather than emit a normal diagnostic.
- `TRANSFER` is sensitive to byte counts, descriptor bounds, class sizes, deferred character length, source contiguity, and `se->loop` state. Mistakes in `source_bytes`, `dest_word_len`, cleanup ordering, or loop-bound adjustment can cause wrong-code, leaks, or out-of-bounds copies in generated code.
- Class and unlimited polymorphic handling depends on finding the correct class reference, saved descriptor, vtab size, and length metadata. Array elements of class type are handled by stripping back to the class reference; this is fragile across expression-tree shape changes.
- String-producing paths allocate temporaries and rely on `se->post` cleanup. Dropped post blocks would leak generated-code memory; premature frees would invalidate returned string pointers.
- `ASSOCIATED` has separate scalar, array, class, procedure-pointer, optional-target, zero-length-array, and zero-length-character rules. Small condition changes can alter Fortran standard semantics.
- ISO C binding array pointer setup computes descriptor offset from lower bounds and strides. Off-by-one errors in `SHAPE`/`LOWER` scalarization would produce descriptors that point to the wrong logical element.
- IEEE lowering intentionally maps some operations to builtins and manually preserves FP state for selected functions. Missing state save/restore, wrong kind conversion, or wrong signaling/quiet comparison choice can change exception behavior.
- Atomic lowering chooses builtin variants by element byte size and uses `MEMMODEL_RELAXED`. This assumes supported atomic sizes and Fortran memory semantics matching the chosen relaxed operations.
- Coarray handling has multiple mode-specific code paths. Runtime calls require exact token/offset/image/stat/errmsg conventions, and single-image shortcuts must still satisfy observable `STAT` behavior.
- `conv_intrinsic_event_query` mutates an array reference temporarily to obtain a full descriptor, then restores it. This is stateful and brittle if future code holds aliases to the reference object.
- The visible line `gfc_add_block_to_block (&argse.pre, &argse.pre);` in the event array-index loop appears suspicious because it adds a block to itself rather than to `se.pre`; it may be harmless due to an empty block or a latent typo, but it is an unresolved risk visible in this chunk.
- `MOVE_ALLOC` handles scalar, array, class, coarray, deferred character, allocatable component, status, and errmsg cases. The ordering of deallocation, descriptor copy, source nulling, token clearing, and final-label insertion is semantically important.

## Unresolved Cross-Chunk References

- The beginning of `gfc_conv_intrinsic_sizeof` and its setup of `arg`, `argse`, `byte_size`, `source_bytes`, `lower`, `upper`, and `tmp` are outside the requested range.
- Many dispatcher targets are defined earlier in `trans-intrinsic.cc`, so their behavior is only referenced here: numeric conversion, rounding, bit intrinsics, min/max reductions, location intrinsics, coarray send/get, system routines, and array reduction machinery.
- The definitions of `gfc_se`, `gfc_ss`, `gfc_loopinfo`, descriptor layout, class layout, coarray token/offset protocol, and libgfortran function declaration globals live in headers and other translation units.
- Runtime semantics for the emitted `gfor_fndecl_*` calls are outside this chunk, especially string helpers, selected-kind helpers, coarray collectives/atomics/events, and IEEE FP state hooks.
- `gfc_trans_sync_stat` is declared but not defined here; `MOVE_ALLOC` correctness for `STAT` and `ERRMSG` depends on the implementation in `trans-stmt.cc`.
- The scalarizer contracts that guarantee `se->loop`, `se->ss`, and temporary-array descriptors are valid for `TRANSFER`, inline reductions, and intrinsic library calls are established by earlier/later scalarization code outside this chunk.

