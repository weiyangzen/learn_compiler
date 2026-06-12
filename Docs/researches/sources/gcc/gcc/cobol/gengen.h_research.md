# Research: sources/gcc/gcc/cobol/gengen.h

## Purpose
`gengen.h` defines the low-level GENERIC-building toolkit used by the COBOL front end. It wraps GCC `tree` construction behind a more uniform API for declaring variables, building control flow, emitting calls, handling scopes, and manufacturing helper data structures. It also publishes the per-function and per-translation-unit state objects that the generator keeps while lowering COBOL into GCC GENERIC.

## Important APIs/Data Structures
- `gg_variable_scope_t` defines storage/lifetime classes: `vs_stack`, `vs_static`, `vs_file_static`, `vs_external`, `vs_external_reference`, and `vs_file`.
- `gg_function_t` is the central mutable state for one generated COBOL routine. Important fields include `function_decl`, `bind_expr_stack`, `statement_list_stack`, `current_section`, `current_paragraph`, `perform_exit_address`, `list_of_procedures`, `pseudo_return_index`, `entry_switch_*`, and metadata such as `has_initial`, `has_recursive`, `is_function`, and `program_id_number`.
- `cbl_translation_unit_t` aggregates file-global state: `trans_unit_decl`, source filename, the function stack, and a map of translation-unit-scope variable declarations.
- Type and constant macros such as `INT`, `SIZE_T`, `CHAR_P`, `VOID_P`, `FILE_P`, and cached nodes like `integer_zero_node` consumers use through extern declarations.
- Core APIs include translation-unit setup (`gg_build_translation_unit`), statement and declaration emission (`gg_append_statement`, `gg_append_var_decl`), variable declaration/definition helpers (`gg_declare_variable`, `gg_define_variable`, typed convenience wrappers), casting and arithmetic helpers, control-flow constructors (`gg_if`, `gg_while`, `gg_create_goto_pair`), call helpers (`gg_call`, `gg_call_expr`, `gg_call_expr_list`), context management (`gg_push_context`, `gg_pop_context`), function lifecycle (`gg_define_function`, `gg_finalize_function`), and runtime/builtin helpers (`gg_memcpy`, `gg_malloc`, `gg_strlen`, `gg_exit`, etc.).

## Control Flow
This header exposes a deliberate lowering model. A caller first creates a translation unit and function context, then builds GENERIC by appending declarations and expressions to the active statement list. Context stacks separate lexical scopes from nested statement-list constructs like `IF` and `WHILE`. The `IF`/`ELSE`/`ENDIF` and `WHILE`/`WEND` macros are thin syntax sugar over stack-sensitive helpers, so callers are expected to follow the exact pairing discipline. Function finalization is deferred until file exit, suggesting a two-stage control flow: emit trees during parse, then hand the completed function declarations to GCC later.

## Dependencies
- Depends directly on GCC front-end internals through `tree` nodes, type nodes, `location_t`, and GC-managed externs.
- Depends on COBOL semantic types such as `cbl_field_t`, `cbl_proc_t`, and other structs referenced in function state.
- Provides shared state (`gg_trans_unit`, `current_function`) that higher-level generator modules consume.
- Bridges to runtime helper functions by naming them as strings in call constructors rather than wrapping each one in separate front-end abstractions.

## Integration Points
- `genapi` implementations use these helpers to translate parser requests into GCC trees.
- Arithmetic support in `genmath.cc` depends on typed variable helpers, call helpers, indirect memory access, and statement-list control flow utilities.
- File-scope variable lookup through `gg_trans_unit_var_decl` supports modules that need to recover translation-unit statics created earlier.
- The exposed `gg_function_t` fields show integration with paragraph/section handling, PERFORM dispatch, ENTRY dispatch, and exception/declarative bookkeeping in other COBOL generator modules.

## Risks
- The header exports substantial mutable internal state, especially `current_function`, which makes correctness dependent on stack discipline across many modules.
- Macro-based control-flow entry points can silently corrupt generator state if callers omit `ELSE`/`ENDIF` or `WEND`.
- The abstraction layer is intentionally thin over GCC internals. That keeps power high but reduces insulation from GCC API or semantic changes.
- Several interfaces use variadic argument lists terminated by `NULL_TREE`, which is concise but brittle and difficult to verify statically.

## Test/Build Signals
- The header’s GC-annotated externs and GCC-specific node macros imply this code must build inside the GCC front-end environment rather than as an isolated library.
- Correctness is signaled less by unit tests in this file and more by successful downstream gimplification/finalization of generated trees.
- Comments document historical performance concerns such as control-flow graph blowups and file-static workarounds; regression tests around nested functions, PERFORM dispatch, and file-scope data would be valuable build signals for users of this API.
