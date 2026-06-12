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
