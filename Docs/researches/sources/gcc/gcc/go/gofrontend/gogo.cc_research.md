# Research: sources/gcc/gcc/go/gofrontend/gogo.cc

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_72a14be67354_0001: lines 1-9045
- chunk_2ab4d6623bd0_0002: lines 9046-9825

## Synthesized Findings

### chunk_72a14be67354_0001 lines 1-9045

# Chunk Research: chunk_72a14be67354_0001

Source path: `sources/gcc/gcc/go/gofrontend/gogo.cc`  
Line range: 1-9045

## Scope

This chunk covers the bulk of `gogo.cc`, from file setup through most of `Named_object::get_backend`. It defines and implements the central Go frontend IR coordinator (`Gogo`), function/block lowering and backend emission, declarations and variables, constant export/import, type-declaration method carry-over, unknown-name resolution, and most named-object traversal/export/backend dispatch. The file continues after this chunk; the chunk ends inside `Named_object::get_backend`, before the later `Bindings` and `Traverse` implementation details are visible.

## APIs And Responsibilities

### `Gogo`

`Gogo` owns the frontend-wide compilation state and high-level passes. Its constructor seeds the predeclared universe: integer, float, complex, `uint`, `int`, `uintptr`, aliases `byte` and `rune`, `bool`, `string`, `error`, `any`, constants `true`, `false`, `nil`, `iota`, and builtin declarations such as `new`, `make`, `len`, `cap`, `print`, `println`, `panic`, `recover`, `close`, `copy`, `append`, `complex`, `real`, `imag`, and `delete`.

Public behavior in this chunk includes:

- Package naming and symbol naming: `pkgpath_for_symbol`, `hash_string`, `pkgpath`, `set_pkgpath`, `pkgpath_symbol`, `set_prefix`, `message_name`, `package_name`, `set_package_name`, and `is_main_package`.
- Import handling: `import_package`, `lookup_init`, `add_import_init_fn`, `update_init_priority`, `recompute_init_priorities`, and `init_imports`.
- Runtime metadata setup: `register_gc_vars`, `build_type_descriptor_list`, `register_type_descriptors`, `initialization_function_decl`, and `create_initialization_function`.
- Name/binding management: `current_bindings`, `lookup`, `lookup_in_block`, `lookup_global`, `add_imported_package`, `register_package`, `pkgpath_symbol_for_package`, `start_function`, `finish_function`, `start_block`, `finish_block`, `add_erroneous_name`, `add_unknown_name`, `declare_function`, label helpers, declarations, variables, dot imports, `go:linkname`, and file-scope clearing.
- Whole-tree passes: specific hash/equality function generation, traversal, type verification, lowering, builtin-call lowering, method finalization, type determination, type checking, global initializer dependency capture, evaluation ordering, shortcut removal, flattening, recover-thunk construction, interface method table generation, return checking, export emission, C header emission, named type conversion, and debug dumping.

Important mutable `Gogo` state seen here includes `package_`, `functions_`, `globals_`, `file_block_names_`, `imports_`, `packages_`, `init_functions_`, `imported_init_fns_`, package path/prefix flags, import maps, `need_init_fn_`, `gc_roots_`, `type_descriptors_`, `interface_types_`, `specific_type_functions_`, imported inlinable/inline function queues, and flags tracking special imports and options.

### `Function`

`Function` represents a Go function body and metadata. This chunk implements construction, result-variable creation and update, method/nointerface flags, closure variable creation and closure struct construction, label tracking and goto validation hooks, receiver type rewriting, recover-thunk body swapping, traversal, type determination, function descriptor creation, defer-stack marker creation, export/import support, backend symbol naming and declaration creation, backend body generation, defer wrappers, and return statement synthesis.

The backend-facing methods are `backend_name`, `get_or_make_decl`, `get_decl`, `build`, `build_defer_wrapper`, and `return_value`. They cooperate with `Backend`, `Translate_context`, `Runtime`, and `Type` to translate frontend blocks, variables, results, closure/static-chain data, heap-copied parameters, defer cleanup, and descriptors.

### `Block` And `Bindings_snapshot`

`Block` owns a lexical statement list, its local `Bindings`, and source location bounds. It supports adding/replacing/inserting statements, traversal, type determination, fallthrough testing, inline export body formatting, inline import body parsing, and backend block construction.

`Bindings_snapshot` records binding definition counts along an enclosing-block chain at a label/goto point. It enforces Go goto rules by detecting jumps into blocks and jumps over variable declarations.

### `Function_declaration`

This chunk handles method-declaration flags, nointerface state, receiver type rewriting, importing an inlinable function body from export data into a real inline-only `Function`, descriptor creation, backend naming/declaration, descriptor materialization, and signature type checks.

### `Variable` And `Result_variable`

`Variable` covers normal parameters, receivers, globals, locals, closure variables, sink globals, heap variables, type-switch variables, and variables inferred from tuple/range/channel contexts. It implements initializer traversal, lowering, flattening, preinit block management, type inference and validation, initial backend value generation, preinit block backend generation, initializer dependency recording, export/import, and backend variable creation.

`Result_variable` creates backend locals for named/unnamed results, including heap result variables and address-taken flags.

### `Named_constant`, `Type_declaration`, `Unknown_name`, And `Named_object`

`Named_constant` determines constant types, sets iota values by traversal, records error constants, exports/imports constants, and creates backend named-constant expressions.

`Type_declaration` temporarily holds methods declared before a real named type is known, then transfers them to the resolved `Named_type`, following aliases or forward declarations where possible.

`Unknown_name` stores a late-bound reference and records its resolved `Named_object`.

`Named_object` is the tagged union for constants, types, type declarations, variables, result variables, functions, function declarations, packages, sinks, unknowns, and erroneous names. This chunk covers factory methods, error-message naming, conversion from declarations to definitions, location dispatch, traversal dispatch, export dispatch, variable backend dispatch, debug dumping, and most backend dispatch.

## Control Flow And Pass Pipeline

The visible pipeline is staged and stateful:

1. Construction seeds the universe scope and builtin declarations.
2. Parsing-time APIs set package/import state, open functions and blocks, add declarations, labels, statements, variables, constants, and types.
3. `define_global_names` resolves package-scope unknowns against predeclared globals after parsing, imports `runtime` for a true main package, and reports conflicts between file-block imports and package-block declarations.
4. `clear_file_scope` removes per-file imports and reports unused imports after each file.
5. Tree-wide normalization and checking passes run through `Gogo::traverse`:
   - `lower_builtin_calls`
   - `finalize_methods`
   - `determine_types`
   - `verify_types`
   - `lower_parse_tree`
   - `add_conversions`
   - `remove_deadcode`
   - `create_function_descriptors`
   - `record_global_init_refs`
   - `order_evaluations`
   - `remove_shortcuts`
   - `flatten`
   - `build_recover_thunks`
   - `check_types`
   - `check_return_statements`
   - `convert_named_types`
   - `write_specific_type_functions`
6. Export emission (`do_exports`) marks inline candidates with a small heuristic budget, serializes package metadata and optional inline bodies, and may write a runtime C header.
7. Backend emission (`write_globals`) builds interface method tables, descriptors, globals, constants, functions, variables, init statements, type descriptor lists, GC root registration, package init calls, sorted variable initialization, user init calls, and finally writes global definitions to the backend.

The exact pass order is not enforced in this chunk as one top-level driver function, but individual methods encode ordering assumptions. For example, global initializer dependency recording happens after lowering; shortcut removal expects evaluation ordering around `&&`/`||`; named types must be converted before backend type finish; and global write-out assumes methods/tables/descriptors and initializers are ready.

## Important Control-Flow Details

- `import_package` validates import path syntax, special-cases `unsafe` and `embed`, reuses cached imports, handles blank/dot/aliased imports, maps paths through importcfg tables, opens export data through `Import::open_package`, imports definitions, and records package init metadata.
- Imported init priorities are recomputed as a graph walk over `Import_init::precursors`; `init_imports` calls non-dummy imported init functions in sorted priority order only for the main package.
- `Find_vars` recursively walks variable initializers, temporaries, and reachable local function/bound method bodies to detect global initializer dependencies. LHS traversal behavior changes under `lhs_is_ref_`.
- `sort_var_inits` performs dependency sorting while preserving declaration order among ready variables and reports simple self and two-variable cycles.
- `write_globals` distinguishes static global initializers from init-function assignments, creates init functions on demand, handles sink variables for side effects, registers GC roots before ordinary variable init statements, sorts dependent variable init statements, calls user init functions last, and only writes definitions if no errors are known.
- `start_function` builds the initial function block, receiver and parameter variables, result variables, special `init` function naming, nested function naming, sink handling, method attachment to named or forward-declared receiver types, and the open-function stack entry.
- `Lower_parse_tree` lowers constants safely around iota, lowers expressions post-subexpression, repeatedly lowers statements/expressions until stable, and handles imported inlinable function bodies after initial lowering.
- `Order_eval` hoists side-effecting expressions into temporaries or statements, with special handling for assignments, zero-result calls, thunks, multi-result calls, and global-variable preinit statements.
- `Shortcuts` rewrites `&&`/`||` expressions into temporary-backed `if` blocks, then orders and recursively removes shortcuts inside the generated left/right evaluation block.
- `Flatten` repeatedly flattens statements and expressions until stable and creates top-level temporaries for non-escaping address-taken locals that need longer lifetime.
- `Build_recover_thunks` transforms functions that call `recover` into a pair of functions: the visible original becomes a thunk that passes `runtime.canrecover(__builtin_return_address(0))`; the moved body receives an extra boolean parameter that replaces direct recover calls through `Convert_recover`.
- `Function::build` constructs backend parameter lists, receiver pointer shims, heap copies of address-taken parameters/results, closure variables, defer-stack setup, function body blocks, local initializers, exception/finally wrappers for defer, and function descriptors.
- `Block::traverse` permits insertion before or after the current statement; before-inserted statements are deliberately not traversed in that same pass, while after-inserted statements are traversed later.
- `Function_declaration::import_function_body` parses inline export body text, recreates a function block and parameter/result bindings, imports statements, determines/lower types, and records the resulting function as imported inline-only code.

## State And Invariants

- `Gogo::pkgpath()` and `pkgpath_symbol()` assert `pkgpath_set_`; package name setup is responsible for initializing package path and registering `package_`.
- `Gogo::functions_` is an open stack; current bindings and blocks depend on it being balanced by `start_function`/`finish_function` and `start_block`/`finish_block`.
- `Variable::seen_`, `init_is_lowered_`, `init_is_flattened_`, and `determined_type_` guard recursive initializer loops and repeated pass work.
- `Function::descriptor_` must not coexist with a closure variable when creating function descriptors for bare function values.
- `Function::swap_for_recover` asserts shared enclosing/location state and no backend declarations or defer stacks have been created yet.
- `Named_object` classification gates every union member access. Many paths use `go_unreachable` for impossible classifications.
- Imported inline function conversion mutates a function declaration into a function in the imported package or receiver type method set.
- `Gogo::specific_type_functions_are_written_` prevents hash/equal functions from being queued after generation begins.
- `Gogo::named_types_are_converted_` is set after builtin/runtime type conversion and pointer-type finishing.
- Backend variables/functions/constants are cached in their owning objects (`Variable::backend_`, `Result_variable::backend_`, `Named_constant::bconst_`, `Function::fndecl_`, `Function_declaration::fndecl_`).

## Dependencies

This chunk depends heavily on sibling frontend classes declared elsewhere:

- Lexing and diagnostics: `Lex`, `go_error_at`, `go_inform`, `saw_errors`, `Linemap`, `Location`.
- Name encoding and package behavior: hidden-name helpers from `Gogo`, `Package`, `Bindings`, `Import`, `Export`, `Import_function_body`, `Export_function_body`.
- IR nodes: `Type`, `Named_type`, `Function_type`, `Interface_type`, `Struct_type`, `Array_type`, `Map_type`, `Channel_type`, `Expression` and many expression subclasses, `Statement` and many statement subclasses, `Temporary_statement`, `Label`.
- Runtime/backend integration: `Runtime::make_call`, `Backend`, `Bfunction`, `Bvariable`, `Bstatement`, `Bexpression`, `Btype`, `Bblock`, `Backend_name`, `Translate_context`.
- Utility macros/containers: `go_assert`, `go_unreachable`, `Unordered_map`, `Unordered_set`, STL vectors/lists/maps/sets, `IS_ABSOLUTE_PATH`, C string functions, `strtol`, `errno`, and file output through `std::ofstream`.

## Risks And Edge Cases

- Several transformations explicitly skip or partially handle `switch` statements because pre-inserting temporaries before a whole switch is not always semantically precise. Comments identify this as a known limitation in evaluation ordering and shortcut removal.
- Global initializer dependency detection recurses through variable initializers, temporaries, and local function bodies. It uses seen sets to prevent loops, but cycle diagnostics in `sort_var_inits` are limited and may not fully describe longer dependency cycles.
- Import path validation is strict and reports frontend errors for UTF-8, NUL, control characters, backslashes, whitespace, absolute paths, and punctuation. Any upstream import path normalization changes must stay aligned.
- Dot imports can collide with package-block declarations across files. This chunk defers some conflicts through `file_block_names_`, so diagnostics depend on later `define_global_names`.
- The recover-thunk transformation is delicate: it swaps function bodies and then adjusts receiver status, parameter bindings, result variables, and recover-call arguments. It asserts that backend declarations have not yet been emitted.
- Defer handling wraps function bodies in backend exception/finally constructs and conditionally re-returns named results; regressions here affect panic/recover/defer semantics and stack splitting.
- Inline export/import serializes source locations, indentation, function signatures, escape notes, and body lengths in a custom format. Parsing is defensive but string-format changes must remain compatible.
- Backend visibility rules combine package ownership, hidden names, methods, init/main names, thunks, asm names, inline references, linkname export, nointerface, nosplit, noinline, recover, and defer-return-address state. Small flag changes can affect ABI, link visibility, or inlining.
- `write_globals` uses init-function context only when needed. Paths that create non-static global initializers must ensure `init_fndecl` and `init_bfn` are initialized before backend statements are created.
- `register_gc_vars` builds runtime root metadata from all pointer-containing globals except selected runtime internals. Incorrect filtering or ptrdata/gcdata metadata affects garbage collection.
- Type descriptor list registration in main uses imported init names to derive package symbols plus a hard-coded `"main"` list symbol. This coupling depends on naming helpers outside the visible chunk.
- `write_c_header` has a bounded loop guard for type dependency ordering but assumes parsed/type-checked structs make unresolved loops impossible.
- Many error paths intentionally continue with error nodes or backend error variables; later passes assume `saw_errors()` protects backend emission from invalid IR.

## Unresolved Cross-Chunk References

- This chunk ends inside `Named_object::get_backend`; the remainder of that method and all subsequent `Bindings` implementation details are outside the requested range.
- `Gogo` helper methods referenced here but not implemented in this chunk include hidden-name packing/unpacking, generated symbol/name helpers, init/dummy init naming, function/global backend naming, sink/error name tests, type descriptor list symbol helpers, `pkgpath_symbol_from_init_fn_name`, `var_depends_on`, `initializer_for_embeds`, `set_need_init_fn`, `import_unsafe`, and likely other declaration utilities.
- The definitions of core classes (`Type`, `Expression`, `Statement`, `Bindings`, `Package`, `Import`, `Export`, `Runtime`, `Backend`, `Translate_context`, `Label`, `Named_constant`, `Result_variable`, and declaration/value structs) are mostly in headers or other source files. Their exact invariants are inferred from calls in this chunk.
- The top-level driver that orders all `Gogo` passes is not visible here. The report describes local pass dependencies and visible methods, not the complete compiler pipeline entry point.
- The chunk includes only the start of the later file tail; `Traverse` default method implementations and remaining binding/name resolution behavior appear after line 9045 and must be researched in a later chunk.


### chunk_2ab4d6623bd0_0002 lines 9046-9825

# Chunk Research: chunk_2ab4d6623bd0_0002

Source path: `sources/gcc/gcc/go/gofrontend/gogo.cc`
Line range: 9046-9825

## Scope

This chunk covers the latter part of the `Bindings` implementation and several small infrastructure classes in the Go frontend IR:

- file-scope cleanup and lookup in `Bindings`;
- duplicate-definition resolution for `Named_object` entries;
- definition-order traversal and type-determination over bindings;
- label backend materialization for named and unnamed labels;
- imported package alias/use tracking;
- traversal recursion guards in `Traverse`;
- statement insertion support for lowering passes.

The chunk starts inside `Bindings::clear_file_scope`; the setup of the loop and the preceding keep conditions begin before line 9046. It ends at the close of `Statement_inserter::insert`.

## Main APIs And Entry Points

- `Bindings::clear_file_scope(Gogo*)` removes per-file names from a package binding contour after a source file is processed. In the visible tail, imports, package aliases, and non-method `init` functions are erased from `bindings_` and recorded through `Gogo::add_file_block_name`.
- `Bindings::lookup(const std::string&) const` searches the current contour and recursively searches `enclosing_`, returning `resolve()` for local hits.
- `Bindings::lookup_local(const std::string&) const` searches only the current contour and returns the stored `Named_object*` without resolving unknown indirections.
- `Bindings::remove_binding(Named_object*)` removes a named object from both `bindings_` and `named_objects_`; it is documented as a special case for recover-call thunk handling.
- `Bindings::add_method(Named_object*)` appends a method to `named_objects_` without adding it to the lookup map, preserving a single top-level emission list.
- `Bindings::add_named_object_to_contour(Contour*, Named_object*)` is the low-level insert/merge routine behind the public `add_*` helpers.
- `Bindings::new_definition(Named_object*, Named_object*)` handles redeclarations, forward references, declarations upgraded to definitions, duplicate imports, and redefinition diagnostics.
- `Bindings::add_named_type`, `add_function`, `add_function_declaration`, and `define_type` are convenience wrappers that construct or complete `Named_object` records.
- `Bindings::mark_locals_used()` suppresses unused-local diagnostics after some parse errors by marking all local variables in the definition list as used.
- `Bindings::traverse(Traverse*, bool)` is the binding-level traversal dispatcher over definitions plus selected declarations.
- `Bindings::determine_types(Gogo*)` determines function, variable, and constant types and sets `Gogo::need_init_fn` when global initialization or GC-root registration is required.
- `Bindings::debug_dump()` and `debug_go_bindings(Bindings*)` print binding state to stderr for debugger use.
- `Label::clear_refs`, `get_backend_label`, `get_addr`, and `create_dummy_label` manage named-label snapshots and backend labels.
- `Unnamed_label::get_definition` and `get_goto` lazily create backend labels used by lowered control-flow statements.
- `Package` methods in this chunk manage package identity, alias records, fake-use bookkeeping, and type determination for imported constants.
- `Traverse::~Traverse`, `remember_type`, `remember_expression`, and the default virtual callbacks define traversal lifetime and recursion guards.
- `Statement_inserter::insert(Statement*)` inserts lowering-generated statements before the current block statement or into a global variable preinit block.

## Control Flow

`Bindings::clear_file_scope` iterates `bindings_` with an erase-safe iterator. Names selected for removal are first passed to `Gogo::add_file_block_name`, then erased from the contour. The removed objects are not removed from `named_objects_` here, so the definition list remains an emission/traversal record while the declaration lookup map is reset for the next file.

Lookup is split between recursive and local forms. `lookup` checks `bindings_`, resolves the object on a hit, and otherwise delegates to `enclosing_`. `lookup_local` only checks the current map and intentionally does not call `resolve`; callers that care about the placeholder object itself can inspect it.

Insertion through `add_named_object_to_contour` asserts that the object is already resolved and is not the sink name. A new contour entry is appended to `named_objects_` unless it is only a type declaration, function declaration, or unknown placeholder. Existing entries are either treated as a duplicate import of the same package object or passed to `new_definition`.

`new_definition` is a classification-driven merge. Important paths include:

- erroneous new objects replace non-erroneous old objects early;
- erroneous old objects absorb later definitions;
- unknown placeholders recursively follow any already-known real object or are linked to the new object through `Unknown_name::set_real_named_object`;
- type declarations ignore repeated declarations and are upgraded in place when a real type definition arrives;
- parameter/result redeclarations are ignored here because the parser has already diagnosed them;
- selected function declarations are upgraded to definitions for predeclared hash/equality functions, the synthetic `main` declaration, and imported inline-only bodies if the signatures are valid redeclarations.

All other duplicates emit a redefinition error at the new location, mark both objects as redefinitions, and optionally emit an informational previous-definition location when it is known and not predeclared.

`Bindings::traverse` first walks `named_objects_` by index instead of iterator because traversal can append new global objects. When expression or type traversal is requested, it also walks declarations for function-declaration signatures and methods attached to type declarations. When function-declaration traversal is requested, it separately invokes `Traverse::function_declaration`.

`Bindings::determine_types` also walks by index because type determination can add bindings. It determines types for functions, variables, and constants. For globals, it sets the package-level need for an initialization function if the variable has an interface type, a nonconstant initializer, a nonconstant composite literal, or a pointer-containing type that must be registered as a GC root.

Label and unnamed-label backend conversion is lazy. The first request obtains the current frontend function through `Translate_context::function()`, then asks the backend for a `Blabel` inside the current `Bfunction`. Later requests reuse the cached `blabel_`. Named labels can also produce a label-address expression for deferred-recover support; unnamed labels produce definition and goto backend statements.

Package alias/use control flow is per imported package. `add_alias` creates one `Package_alias` per alias string. `note_usage` requires the alias to exist and increments its count. `forget_usage` removes a previously recorded fake expression use and reports "imported and not used" when the last fake use disappears. `clear_used` clears fake uses only when a dot import had more real uses than tracked fake uses, then resets all alias records for the next file.

`Traverse::remember_type` treats error types as already seen, asserts that the traversal is expression/type-aware, and only records named, array, and interface types because those are the type shapes that can form relevant cycles. `remember_expression` has no traversal-mask assertion, allowing statement-only walks to deduplicate specific expressions.

`Statement_inserter::insert` first records inserted statements in the optional `statements_added_` set. It then inserts into a block before `*pindex_` and increments the index so traversal continues past the inserted statement. For global variable initializer lowering, it appends the statement to the variable's preinit block. If neither destination exists, it asserts that errors have already been seen.

## State And Data

- `Bindings` owns an optional enclosing contour, a declaration lookup map `bindings_`, and an ordered definition list `named_objects_`. The map and list intentionally differ: declarations and unknowns may live only in the map, while methods may live only in the list.
- Duplicate-resolution state is stored in `Named_object` classification and payload unions. This chunk mutates unknown objects, type declarations, function declarations, type named-object backpointers, and redefinition flags.
- `Gogo::need_init_fn` is set from binding type determination and later affects initialization-function generation outside this chunk.
- `Label` stores pending goto binding snapshots in `refs_`, a definition snapshot in `snapshot_`, a use flag, loop-depth classification, and cached backend label state.
- `Unnamed_label` stores source location, optional `derived_from_` statement, and cached backend label state.
- `Package` stores package path, optional symbol path, package clause name, imported package bindings, current file aliases, latest import location, and a mutable set of fake-use `Expression*` entries.
- `Traverse` owns lazily allocated pointer-identity hash sets for seen types and expressions. The destructor releases those sets.
- `Statement_inserter` is a lightweight destination object: either a block plus mutable statement index, or a `Gogo`/global `Variable` pair, plus an optional non-owning set of inserted statements.

## Dependencies

This chunk depends on frontend IR classes declared mainly in `gogo.h`: `Named_object`, `Unknown_name`, `Named_type`, `Function`, `Function_declaration`, `Function_type`, `Variable`, `Named_constant`, `Type_declaration`, `Block`, `Statement`, `Expression`, `Bindings_snapshot`, `Package_alias`, `Translate_context`, and `Backend`.

It also depends on:

- `Gogo` services including `add_file_block_name`, `is_sink_name`, `unpack_hidden_name`, `pkgpath_for_symbol`, `message_name`, `need_init_fn`, and `set_need_init_fn`;
- type and expression APIs such as `Type::traverse`, `Type::interface_type`, `Type::has_pointer`, `Expression::is_constant`, `Expression::is_composite_literal`, and `Expression::is_nonconstant_composite_literal`;
- backend interfaces for labels, label addresses, label-definition statements, and goto statements;
- diagnostics and assertions through `go_error_at`, `go_inform`, `go_assert`, `go_unreachable`, and `saw_errors`;
- location helpers from `Linemap`, especially unknown and predeclared location checks.

Several direct callers are outside this chunk: import handling adds package aliases, `Gogo::clear_file_scope` delegates to `Bindings::clear_file_scope`, lowering passes construct `Statement_inserter`, traversal users rely on `remember_type` and `remember_expression`, and backend generation consumes the `named_objects_` definition order.

## Risks And Edge Cases

- The requested range starts at line 9046, inside `Bindings::clear_file_scope`; earlier conditions in the same function decide that package objects and imports are also removable.
- `Bindings::clear_file_scope` erases from `bindings_` but not from `named_objects_`. That split is intentional but risky for future changes: callers must know whether they need declarations or definitions.
- `add_named_object_to_contour` relies on callers not passing unresolved or sink objects. Violations are assertion failures, not recoverable diagnostics.
- `new_definition` has an explicit FIXME that unused `new_object` records are not freed. This matters for memory ownership analysis but is probably accepted in compiler lifetime allocation.
- Unknown-name resolution can recurse through a real named object. Cycles are not expected; correctness depends on parser/name-resolution invariants.
- Function-declaration upgrades are narrowly allowed. The signature check in `Function_type::is_valid_redeclaration` is the key guard; otherwise a declaration/definition pair becomes an ordinary redefinition error.
- Traversal by vector index permits append-during-walk behavior but can also traverse newly added definitions in the same pass. Pass authors must account for that.
- `Bindings::traverse` additionally walks declaration-only method types attached to type declarations. Missing this path in new traversal modes can leave signatures unvisited.
- `Bindings::determine_types` sets the init-function requirement based on global variables only. Local variables added to the same binding list are skipped, so `Variable::is_global` must remain accurate.
- Package fake-use tracking asserts when `forget_usage` is asked to forget an expression not in `fake_uses_`. The parse/lowering pipeline must keep fake-use expression identity stable.
- `Package::clear_used` constructs dot aliases as `"." + package_name()`, so it requires the package name to have been set.
- `Traverse::remember_type` only records named, array, and interface types. If a different anonymous type shape becomes cyclic in future IR, traversal could recurse unexpectedly.
- `Statement_inserter::insert` increments the caller-owned statement index after block insertion. Traversal code must pass the live index pointer for correct ordering and to avoid reprocessing inserted statements.

## Unresolved Cross-Chunk References

- The full beginning of `Bindings::clear_file_scope`, including all keep/removal predicates, is before this chunk.
- Public `Bindings` inline wrappers and iterator definitions are in `gogo.h`, while many call sites are earlier in `gogo.cc` and in other frontend files.
- `Named_object` constructors, `resolve`, classification accessors, mutation helpers, and `Named_object::traverse` are implemented outside this range.
- `Unknown_name::set_real_named_object`, type-declaration method handling, and function/type redeclaration checks are outside this chunk.
- The generation and later consumption of `Gogo::need_init_fn`, including actual initialization-function creation and GC-root registration, are outside this range.
- Label creation, validation of goto snapshots, and use of `Label::get_addr` for deferred recover are visible only through declarations or external call sites.
- Package import parsing, dot-import population, and fake-use creation/removal are outside this chunk.
- Concrete `Traverse` subclasses that override the default unreachable callbacks are implemented throughout the frontend and determine which callbacks are valid for each mask.
- `Statement_inserter` callers in lowering and write-barrier insertion determine whether inserted statements go to a block or to global preinit state.

