# Research: sources/gcc/gcc/cp/except.cc

## Purpose
`except.cc` implements C++ front-end exception semantics: initializing runtime EH entry points, building `throw` and `catch` trees, validating throw/catch types, modeling `noexcept`, and splicing cleanup logic needed for unwinding and return-value destruction.

## Important APIs/Data Structures
- EH runtime setup: `init_terminate_fn`, `init_exception_processing`, `declare_library_fn`, `declare_library_fn_1`.
- Type normalization helpers: `prepare_eh_type`, `eh_type_info`, `build_eh_type_type`, `complete_ptr_ref_or_void_ptr_p`.
- Catch handling: `do_begin_catch`, `do_end_catch`, `push_eh_cleanup`, `initialize_handler_parm`, `expand_start_catch_block`, `expand_end_catch_block`.
- Throw construction: `do_allocate_exception`, `do_free_exception`, `wrap_cleanups_r`, `build_throw`.
- Handler validation: `can_convert_eh`, `check_handlers_1`, `check_handlers`.
- `noexcept` machinery: `check_noexcept_r`, `finish_noexcept_expr`, `expr_noexcept_p`, `explain_not_noexcept`, `build_noexcept_spec`, `type_noexcept_p`, `type_throw_all_p`.
- Deferred warning state: `struct pending_noexcept` and `pending_noexcept_checks`.
- Return-value cleanup support: `maybe_set_retval_sentinel`, `maybe_splice_retval_cleanup`.

## Control Flow
- Startup runs `init_exception_processing`, which ensures `std::terminate`, `__cxa_call_unexpected`, and `__cxa_call_terminate` declarations exist in the front-end symbol tables.
- Catch processing starts in `expand_start_catch_block`: it validates the catch parameter type, canonicalizes it for EH matching, marks the typeinfo as used, emits a cleanup to call `__cxa_end_catch`, calls `__cxa_begin_catch`, and initializes the handler variable either from `__cxa_get_exception_ptr` or a temporary depending on whether construction is needed.
- Catch teardown in `expand_end_catch_block` adds an implicit rethrow for constructor/destructor function-try-block handlers when control falls off the end and the handler is not nested.
- Exception specifications are wrapped with `begin_eh_spec_block` and `finish_eh_spec_block`, using `MUST_NOT_THROW_EXPR` for `noexcept`/`throw()` cases and canonicalized type lists for dynamic exception specifications.
- `build_throw` is the central throw-expression builder. For non-template code it validates operand admissibility, allocates exception storage with `__cxa_allocate_exception`, constructs or copies the thrown object, wraps related cleanups in `MUST_NOT_THROW_EXPR`, computes typeinfo and destructor callback pointers, and emits a call to `__cxa_throw`; for `throw;` it emits `__cxa_rethrow`.
- `check_handlers` walks a try-block's handler list, ensuring `catch (...)` is last and warning when an earlier handler shadows a later one according to `can_convert_eh`.
- `finish_noexcept_expr` and `expr_noexcept_p` traverse expressions with `check_noexcept_r`; if a potentially throwing call, throw-expression, RTTI check, or similar construct is found, the expression becomes `false` and may queue a deferred `-Wnoexcept` warning for not-yet-defined functions.
- `maybe_splice_retval_cleanup` rewrites function or try-block statement lists to insert EH-only cleanup that destroys return values during unwinding when NRVO or throwing cleanups make that necessary.

## Dependencies
- Front-end IR and semantic helpers: `cp-tree.h`, `stringpool.h`, `attribs.h`, `tree-iterator.h`.
- Transactional memory integration: `trans-mem.h`, `record_tm_replacement`, `_ITM_*` runtime variants.
- Target/runtime metadata: `target.h`, EH builtins such as `BUILT_IN_EH_POINTER`.
- Libc nothrow classification: `cfns.h`.

## Integration Points
- Bridges GCC C++ semantics to the Itanium-style runtime interface (`__cxa_throw`, `__cxa_begin_catch`, `__cxa_end_catch`, allocation/free helpers, terminate hooks).
- Feeds tree nodes into later gimplification/lowering stages via `THROW_EXPR`, `MUST_NOT_THROW_EXPR`, `EH_SPEC_BLOCK`, and `CLEANUP_STMT`.
- Interacts with parser/semantic global state such as `current_function_decl`, `current_binding_level`, `processing_template_decl`, `flag_exceptions`, `flag_tm`, and `flag_nothrow_opt`.
- Supports diagnostics by issuing validation errors for invalid throw/catch operands, variable-size types, abstract classes, unreachable handlers, and misleading `noexcept` evaluations.

## Risks
- EH construction depends on exact sequencing around allocation, copy/move construction, and cleanup wrapping; reordering can break termination semantics during exception object initialization.
- The runtime ABI hooks are declared lazily and cached globally, so signature drift or mismatched flags would surface as subtle codegen/runtime failures rather than local compile errors.
- `check_noexcept_r` intentionally ignores `TREE_NOTHROW` for most public functions to avoid ODR issues; changing that policy could make `noexcept` results TU-dependent.
- Catch and throw admissibility checks combine completeness, abstractness, reference-category, and variable-size rules; regressions here can accept invalid code or reject standard-conforming cases.
- Return-value sentinel cleanup rewriting is sensitive to statement-list structure and scope placement, especially around NRVO and try blocks.

## Test/Build Signals
- Many branches are conditioned on user options like `-fexceptions`, `-fnothrow-opt`, `-Wexceptions`, and `-Wnoexcept`, which indicates direct testsuite coverage of diagnostics and semantics.
- Comments cite standard clauses and specific regression cases such as `eh23.C`, `c++/112301`, and `c++/84045`, signaling this file encodes behavior fixed by targeted regression tests.
- Inclusion of generated GC metadata (`gt-cp-except.h`) shows the file contributes GC-managed global state that must remain compatible with GCC's build-time gengtype pipeline.
