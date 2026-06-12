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
