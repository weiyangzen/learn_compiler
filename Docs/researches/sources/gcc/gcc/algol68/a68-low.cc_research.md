# Research: sources/gcc/gcc/algol68/a68-low.cc

## Purpose
This is the main lowering driver from Algol 68 parse-tree nodes to GCC GENERIC. It also owns a substantial amount of shared lowering infrastructure: symbol mangling, SKIP dispatch, reference consolidation, declaration synthesis, checked dereferencing, deep copy, assignation/ascription helpers, allocation helpers, hidden helper-function creation, module prelude/postlude emission, and the top-level dispatcher.

## Important APIs/Data Structures
Symbol plumbing is handled by `a68_get_mangled_identifier`, `a68_get_mangled_indicant`, and `a68_demangle_symbol`.
Default-value dispatch is concentrated in `a68_get_empty` and `a68_get_skip_tree`.
Reference-shape helpers are `a68_ref_counts`, `a68_consolidate_ref`, `a68_checked_indirect_ref`, and `a68_low_deref`.
Declaration builders include `a68_make_anonymous_routine_decl`, `a68_make_proc_identity_declaration_decl`, `a68_make_identity_declaration_decl`, `a68_make_variable_declaration_decl`, and `a68_make_formal_hole_decl`.
Copy/allocation helpers include `a68_low_dup`, `a68_low_ascription`, `a68_low_assignation`, `a68_lower_memcpy`, `a68_lower_alloca`, `a68_lower_malloc`, `a68_lower_tmpvar`, `a68_low_toplevel_func_decl`, and `a68_low_func_param`.
Top-level lowering is split among `lower_module_text`, `lower_module_declaration`, `lower_particular_program`, `a68_lower_tree`, and `a68_lower_top_tree`.

## Control Flow
The dispatcher `a68_lower_tree` switches on `ATTRIBUTE(p)` and routes to specialized lowerers across the entire front end.
Module lowering synthesizes public prelude/postlude functions per module, adds a sentinel guard, optionally wires in implicit `STANDARD` and `POSIX` preludes/postludes, and finalizes publicized declarations.
Particular-program lowering synthesizes `__algol68_main`, wraps the enclosed clause with standard/posix prelude and postlude calls, and finalizes it like a top-level function.
Deep-copy logic in `a68_low_dup` is recursive and type-driven: rows duplicate descriptors and elements, structs duplicate fieldwise, unions branch on active overhead, and scalars without rows are reused.
Assignation lowering distinguishes flexible rows from fixed rows and non-rows, inserting bounds checks, deep copies, and checked indirection as needed.

## Dependencies
This file depends on nearly every other Algol 68 lowering module plus extensive GCC internals such as GENERIC tree builders, cgraph, varpool, builtins, and dump infrastructure.
It is also tightly coupled to parser/type metadata in `NODE_T`, `MOID_T`, `TAX`, `MOIF`, and front-end globals like `A68_MODULE_DEFINITION_DECLS`.

## Integration Points
Every file-specific lowerer ultimately plugs into `a68_lower_tree`.
Runtime helpers from `a68-low-runtime.cc`, range management from `a68-low-ranges.cc`, union helpers from `a68-low-unions.cc`, and row/string helpers are all orchestrated here.
This is the file that turns module-local lowering results into emitted GCC declarations and finalized functions.

## Risks
This module is the highest-risk integration surface because it owns both dispatch and shared semantics for copying, storage, mangling, declaration shape, and module lifecycle.
There are a few semantics that deserve scrutiny: `a68_low_dup` force-enables heap copying regardless of the `use_heap` argument, and module postlude sentinel handling appears inconsistent with the comment in `a68-low-ranges.cc` and deserves end-to-end inspection.
Because many helpers are trusted by all callers, representation mismatches here can cascade through the entire front end.

## Test/Build Signals
Build signals include successful cgraph finalization of synthesized functions, correct emission of global declarations, and absence of internal asserts in deep-copy or assignation paths.
Runtime-oriented signals include working nil checks, correct module prelude/postlude sequencing, correct deep copies of rows/structs/unions, and valid mangled symbol names at link/import boundaries.

