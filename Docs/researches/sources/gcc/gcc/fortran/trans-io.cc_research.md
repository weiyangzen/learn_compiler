# Research: sources/gcc/gcc/fortran/trans-io.cc

## Purpose

This file is the gfortran front-end translation layer for Fortran I/O statements. It converts parsed frontend nodes such as `OPEN`, `CLOSE`, `INQUIRE`, `READ`, `WRITE`, `WAIT`, file-positioning statements, namelist I/O, and `IOLENGTH` into GCC tree IR that calls libgfortran runtime entry points. Its core job is to materialize the runtime parameter records expected by libgfortran, marshal scalar/string/array/derived-type operands into those records, emit the start and end runtime calls for data transfer statements, and generate result branching for `ERR=`, `END=`, and `EOR=`.

## Important APIs and Data Structures

`enum ioparam_type`, `enum iofield_type`, and `enum iofield` classify the different runtime parameter blocks and individual fields. The concrete field inventory comes from `ioparm.def`, so this file is driven by a shared contract with libgfortran rather than a hand-maintained list.

`gfc_st_parameter_field` records metadata for each parameter field: field name, presence mask bit, owning parameter-block type, storage kind, and generated GCC `tree` nodes for the field and optional string-length sibling. `gfc_st_parameter` stores the generated GCC record type for each parameter-block family such as `common`, `open`, `close`, `inquire`, `dt`, and `wait`.

`iocall[]` is the central dispatch table of runtime function declarations. `gfc_build_io_library_fndecls` constructs all libgfortran entry-point decls, including statement-level calls such as `st_open`, `st_read`, `st_write`, `st_inquire`, `st_wait_async`, `st_*_done`, plus transfer helpers for intrinsic scalars, arrays, derived types, and namelist registration.

Two file-scope state variables coordinate multi-step data transfer lowering: `last_dt` tracks whether the current transfer is `READ`, `WRITE`, or `IOLENGTH`, and `dt_parm`/`dt_post_end_block` hold the active data-transfer parameter block plus deferred postprocessing needed after the matching `_done` runtime call.

The helper APIs split into a few groups:

- Parameter population: `set_parameter_tree`, `set_parameter_const`, `set_parameter_value`, `set_parameter_value_chk`, `set_parameter_value_inquire`, `set_parameter_ref`, `set_string`, and `set_internal_unit`.
- Runtime error/result handling: `gfc_trans_io_runtime_check`, `io_result`, `add_case`, and `set_error_locus`.
- Statement translators: `gfc_trans_open`, `gfc_trans_close`, `gfc_trans_backspace`, `gfc_trans_endfile`, `gfc_trans_rewind`, `gfc_trans_flush`, `gfc_trans_inquire`, `gfc_trans_wait`, `gfc_trans_read`, `gfc_trans_write`, `gfc_trans_iolength`, and `gfc_trans_dt_end`.
- Data transfer/namelist lowering: `build_dt`, `transfer_expr`, `transfer_array_desc`, `transfer_array_component`, `transfer_namelist_element`, `get_dtio_proc`, `nml_full_name`, and `nml_get_addr_expr`.

## Control Flow

Initialization starts in `gfc_build_io_library_fndecls`. It synthesizes GCC record types for every runtime parameter struct using `gfc_build_st_parameter`, builds the `iocall[]` declarations, and encodes ABI details such as the padded area in `st_parameter_dt`.

For non-data-transfer statements like `OPEN`, `CLOSE`, `INQUIRE`, `WAIT`, and file-positioning operations, control flow follows a consistent pattern:

1. Create a statement-local parameter-block variable of the appropriate generated record type.
2. Store source location metadata via `set_error_locus`.
3. Populate optional fields and accumulate the runtime mask bits that advertise which fields are present.
4. Marshal `UNIT=` using checked or special-case helpers.
5. Emit the runtime call through the corresponding `iocall[]` entry.
6. Execute deferred post-block copies such as `IOSTAT=` temporaries or string cleanup.
7. Emit `io_result` if the source statement carried `ERR=`, `END=`, or `EOR=` labels.

`build_dt` handles the start of `READ`, `WRITE`, and `IOLENGTH`. It builds the shared `dt` parameter block, sets flags for formatting, record positioning, async, namelist mode, internal-unit descriptors, and result variables, then calls `st_read`, `st_write`, or `st_iolength`. For namelist I/O, it immediately registers each namelist object by recursive calls to `transfer_namelist_element`. After the start call, it emits translation for the statement’s transfer list with `gfc_trans_code_cond`, using the runtime return code as the implied-do exit condition for normal read/write.

`gfc_trans_transfer` lowers each transfer-list element. Scalars go directly through `transfer_expr`. Arrays take one of two paths:

- Direct descriptor transfer through `transfer_array_desc` for plain intrinsic arrays that the runtime can consume as whole descriptors.
- Scalarization through the frontend loop machinery when the array shape/reference is too complex, when bounds checking could observe side effects, or when the element type is derived/class.

`transfer_expr` performs the final type-based dispatch. Intrinsic scalars map to the appropriate `transfer_*` runtime helper. Character data chooses narrow or wide-character runtime calls and passes explicit lengths. Derived/class values first try DTIO resolution with `get_dtio_proc`; if a user-defined transfer routine exists and the operation is not `IOLENGTH`, the lowering switches to `transfer_derived`. Otherwise, non-DTIO derived types recurse through components, and array components recurse again through `transfer_array_component`.

`gfc_trans_dt_end` must be emitted after the transfer list. It calls the matching `_done` runtime routine, appends the deferred post-end block, and then emits `io_result` for `ERR=`, `END=`, and `EOR=` labels. This split start/end protocol is why `dt_parm` and `dt_post_end_block` are stored globally during data-transfer lowering.

## Dependencies

This file sits in the gfortran frontend and depends heavily on GCC tree-building and Fortran lowering infrastructure from headers such as `tree.h`, `gfortran.h`, `trans.h`, `trans-stmt.h`, `trans-array.h`, `trans-types.h`, and `trans-const.h`.

The parameter-field schema comes from `ioparm.def`, and the generated IR is tightly coupled to libgfortran runtime layouts and entry points such as `st_open`, `st_read`, `transfer_integer`, `transfer_array`, `st_set_nml_var`, and `generate_error`. The comments explicitly note that some layout assumptions, especially the `pad` region in the data-transfer parameter struct, must stay aligned with `libgfortran/io/io.h`.

It also depends on frontend semantic analysis having already validated many invariants. Examples include DTIO interface correctness, legality of I/O specifier combinations, and type/category restrictions. When those invariants are violated unexpectedly, this file uses `gcc_assert`, `gfc_internal_error`, or `gfc_error`.

## Integration Points

The source integrates upstream with parsed `gfc_code`, `gfc_dt`, `gfc_open`, `gfc_close`, `gfc_inquire`, `gfc_wait`, `gfc_expr`, `gfc_symbol`, and `gfc_component` nodes produced elsewhere in the frontend. It integrates downstream with libgfortran by constructing the exact parameter records and helper calls the runtime expects.

The namelist path is a notable bridge between frontend symbol/component metadata and runtime reflective behavior. `transfer_namelist_element` exports object names, addresses, array bounds, dtype metadata, and optional DTIO/vtable pointers so the runtime can perform namelist traversal and formatted derived-type I/O.

The DTIO path also integrates with type-bound procedure lookup and derived-type vtable generation. `get_dtio_proc` and the DTIO branch in `transfer_namelist_element` connect normal I/O lowering to the frontend’s derived-type and polymorphism machinery.

Another integration point is the scalarizer and array-descriptor subsystem. `gfc_trans_transfer` relies on descriptor-based lowering when possible, but falls back to frontend loop generation when runtime descriptor transfer would be semantically unsafe or insufficient.

## Risks

The largest structural risk is ABI drift between this translator and libgfortran. Parameter fields are generated from `ioparm.def`, which helps, but some assumptions remain manual, especially the `pad` sizing/alignment logic and the exact interpretation of flag bits and `library_return` values.

Global state around `last_dt`, `dt_parm`, and `dt_post_end_block` makes the data-transfer pipeline stateful. It is correct for the compiler’s current single-threaded statement-lowering model, but it is fragile if future refactoring changes sequencing or introduces reentrancy.

String and array lowering contains many specialized paths: assigned-format labels, internal character units, array-element-to-string slicing, wide character I/O, descriptor versus scalarized array transfer, PDT strings, and polymorphic DTIO. Those paths are easy to regress because each carries distinct ownership, length, or address semantics.

Derived-type recursion is another risk area. Component traversal intentionally skips hidden fields, kind/len parameters, and may convert derived objects to class wrappers for DTIO calls. Any mismatch between component layout assumptions and generated backend declarations could surface as wrong-code rather than a clean frontend failure.

Error handling for large-kind `UNIT=` values is subtle. `set_parameter_value_chk` emits runtime `generate_error` calls for ordinary I/O, while `set_parameter_value_inquire` instead encodes `GFC_INVALID_UNIT` for `INQUIRE`. That distinction is semantically important and could be broken by seemingly local cleanup.

## Test/Build Signals

This file has no self-contained unit tests in place, but it exposes several signals that matter for compiler validation:

- `gcc_assert` and `gfc_internal_error` mark assumptions that should never fail after semantic resolution.
- `gfc_error` is used for at least one explicit frontend sanity check: `INQUIRE` may not contain both `FILE` and `UNIT`.
- Comments reference concrete bug history and behavioral constraints, for example PR58771 for ensuring derived backend types are built before component recursion.
- The code contains explicit runtime-check generation for invalid assigned-format labels and out-of-range `UNIT=` values, so regression coverage should include those diagnostics.

Build confidence for changes here primarily comes from targeted gfortran tests exercising:

- `OPEN`, `CLOSE`, `INQUIRE`, `WAIT`, `REWIND`, `BACKSPACE`, `ENDFILE`, and `FLUSH`.
- Formatted, unformatted, list-directed, namelist, and `IOLENGTH` data transfer.
- Intrinsic scalar kinds, wide characters, arrays, array sections with bounds checking, and internal file I/O.
- Derived types with nested components, PDT strings, CLASS polymorphism, and DTIO procedures.

Any edit to parameter masks, field population order, DTIO selection, or descriptor/scalarization heuristics should be treated as runtime-interface-sensitive and validated with focused gfortran tests plus a normal compiler build.
