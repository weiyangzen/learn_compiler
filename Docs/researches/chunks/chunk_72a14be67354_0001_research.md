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
