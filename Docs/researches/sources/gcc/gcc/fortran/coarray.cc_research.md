# Research: sources/gcc/gcc/fortran/coarray.cc

## Purpose
`coarray.cc` rewrites Fortran coarray expression and code trees for the library coarray implementation. Its main job is to turn coindexed references and related intrinsics into accessor callbacks plus `caf_get`, `caf_send`, `caf_sendget`, or remote presence calls that can run against the target image.

## Important APIs and Data Structures
- `gfc_coarray_rewrite` is the exported entry point. It walks a namespace and contained namespaces when `flag_coarray == GFC_FCOARRAY_LIB`.
- `coindexed_code_callback` and `coindexed_expr_callback` are walker callbacks that identify assignments, intrinsic calls, and coindexed expressions requiring transformation.
- `add_caf_get_from_remote` rewrites a coindexed expression into a `caf_get` intrinsic call with a generated callback and hash.
- `rewrite_caf_send` augments `caf_send`, and converts it to `caf_sendget` when the right-hand side is also coindexed.
- `rewrite_caf_allocated` rewrites remote/coarray `ALLOCATED` checks through `caf_is_present_on_remote`.
- `create_get_callback`, `create_send_callback`, and `create_allocated_callback` synthesize contained accessor procedures.
- `split_expr_at_caf_ref`, `move_coarray_ref`, `remove_caf_ref`, `fixup_comp_refs`, `remove_coarray_from_derived_type`, and `convert_coarray_class_to_derived_type` reshape expressions/types around the coarray reference.
- `create_caf_add_data_parameter_type`, `check_add_new_component`, and `check_add_new_comp_handle_array` build extra derived-type payloads used to pass index subexpressions, temporaries, and caller-image data into accessors.
- File-static state includes `current_code`, `caf_accessor_prepend`, `caf_on_lhs`, and `caf_sym_cnt`.

## Control Flow
`gfc_coarray_rewrite` saves the current namespace, sets `gfc_current_ns`, and walks the code tree. For assignment-like statements, the left-hand side is visited with `caf_on_lhs` set so that direct assignment targets are not rewritten as remote gets, then the right-hand side is processed normally. For intrinsic calls, the callback suppresses traversal for synchronization and atomic operations, rewrites `CAF_SEND`, and avoids reprocessing already rewritten CAF intrinsics.

When a coindexed expression is found on a non-left-hand side, `add_caf_get_from_remote` confirms the coarray ref has explicit image indices, copies the expression, creates a get callback, hashes its symbol, registers the accessor, and replaces the expression with a `caf_get` intrinsic call preserving type, rank, corank, and shape.

Callback creation works by creating a public contained subroutine under the top-level namespace. `split_expr_at_caf_ref` separates the base object and the post-coarray-reference expression, moves coarray image selectors to the outer expression, removes coarray-ness from local dummy types, resolves the local expression, and adjusts rank. The callback then defines formal arguments such as add-data, caller image, buffer/result, and base; emits assignment or pointer-assignment code; and builds add-data derived types for index expressions used by the remote accessor.

`rewrite_caf_send` creates a send callback and appends its hash and procedure expression to the intrinsic argument list. If the RHS is coindexed, it also creates a get callback and switches the resolved intrinsic to `CAF_SENDGET`.

## Dependencies
The file includes `options.h`, `bitmap.h`, and `gfortran.h`. It depends on front-end tree walkers, expression/rank helpers, coarray predicates, symbol/namespace APIs, component and array-spec construction, intrinsic builders, hashing from the class/vtab support, and CAF accessor registration through `gfc_add_caf_accessor`.

## Integration Points
This pass is an expression/code rewrite stage for the library coarray backend. It produces accessor routines and rewritten intrinsic calls consumed by later resolution and translation. It also interacts with class/derived type representation by converting coarray CLASS payloads to derived dummy views and copying derived components without coarray corank. Atomic, lock, unlock, and event operations are deliberately left to their own lowering paths.

## Risks
- The file uses global static rewrite state; nested accessor generation must restore `caf_accessor_prepend` and `gfc_current_ns` correctly.
- Moving refs transfers ownership of `stat`, `team`, image selector expressions, and array specs; missed nulling or copying can leak or double-free.
- Recomputed array specs for sections and vector subscripts must match the expression rank or generated callbacks get wrong dummy shapes.
- Synthetic callback and add-data type names rely on counters and symbol scopes; duplicate or unstable names could break registration.
- LHS suppression is subtle: subexpressions of the left-hand side may still require remote gets after the main target is skipped.

## Test and Build Signals
Useful signals include successful coarray library-mode builds and tests covering remote reads, remote writes, sendget assignment, coindexed RHS in assignments, coarray components inside derived and class objects, ALLOCATED on remote allocatables, array sections/vector subscripts, character coarrays, and nested contained procedures. Build-time failures would likely appear as `gcc_assert` failures in component lookup, callback argument creation, rank resolution, or accessor registration.
