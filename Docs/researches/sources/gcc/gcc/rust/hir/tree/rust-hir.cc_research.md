# Research: sources/gcc/gcc/rust/hir/tree/rust-hir.cc

## Purpose
This translation unit centralizes non-inline HIR node behavior for the Rust frontend. It implements debug/string rendering for crate- and item-level HIR objects, helper formatting utilities such as delimiter wrapping and indentation, recursive module name collection, and a very large set of `accept_vis` methods that bind HIR node classes to the visitor interfaces declared elsewhere.

## Important APIs/data structures
- `indent_spaces(indent_mode)` maintains a process-global indentation counter used by many `to_string()` implementations in this file.
- `get_string_in_delims(std::string, AST::DelimType)` maps parser delimiter enums to printable wrappers.
- `HIR::Crate` copy/assignment and render methods operate on `std::vector<std::unique_ptr<Item>>`, `AST::AttrVec`, and `Analysis::NodeMapping`.
- `Item::item_kind_string(ItemKind)` is the local enum-to-string decoder for HIR item kinds.
- Many concrete HIR node `to_string()` overrides serialize internal state, often by delegating to contained HIR/AST objects such as identifiers, types, expressions, paths, and attributes.
- The bottom half of the file is dominated by `accept_vis` overloads for `HIRFullVisitor`, `HIRExpressionVisitor`, `HIRStmtVisitor`, `HIRTypeVisitor`, `HIRPatternVisitor`, `HIRVisItemVisitor`, `HIRTraitItemVisitor`, `HIRExternalItemVisitor`, and `HIRImplVisitor`.

## Control flow
- Simple helpers run first: indentation state is adjusted before or after generating the current prefix, and delimiter rendering switches on `AST::DelimType`.
- `Crate` copy construction and assignment clone every owned `Item` through virtual `clone_item()` dispatch, preserving value semantics for HIR containers.
- Stringification methods generally assemble outer attrs first, then visibility, then node-specific payload such as names, generic parameters, types, expressions, module contents, or enum variants. Several methods include defensive null-pointer checks and emit debug markers instead of crashing.
- `Module::add_crate_name` recursively forwards into child items, making the module tree participate in crate-name discovery without special traversal code elsewhere.
- Each `accept_vis` method is a thin single-dispatch trampoline that forwards `*this` into the supplied visitor; the repeated definitions are what make the visitor framework usable across all HIR node categories.

## Dependencies
- Includes `rust-hir-*` headers for node definitions, expressions, paths, full HIR aggregates, and visitor interfaces.
- Uses `rust-ast-full.h` and `AST::DelimType`/attribute types for printing.
- Relies on `rust-diagnostics.h` for `rust_debug`, `rust_unreachable`, and assertions.
- Uses `Analysis::NodeMapping` from the HIR map layer to preserve source/analysis identity.

## Integration points
- Parser lowering and semantic passes construct these HIR node types, then later consumers call the methods implemented here for diagnostics, dumps, and generic visitor traversal.
- The metadata exporter, type checker, name resolver, and any other pass using HIR visitors depend on the `accept_vis` implementations in this file to reach concrete node-specific `visit` overloads.
- Debug output and pretty-printing for HIR diagnostics flows through the `to_string()` and `to_debug_string()` methods defined here.

## Risks
- `Crate::operator=` reserves and appends cloned items but never clears existing `items`, so repeated assignment can duplicate the crate contents and leak old logical state. That is the most concrete correctness risk in this file.
- `indent_spaces` keeps mutable static state, so nested or concurrent rendering is not reentrant and can desynchronize indentation after exceptional control flow.
- Many stringifiers fall back to `"nullptr_POINTER_MARK"` after debug logging rather than enforcing invariants, which can mask structural corruption until much later.
- The file is a single point of truth for visitor trampolines; adding a new HIR node but forgetting its `accept_vis` overload here can silently break traversals.

## Test/build signals
- The file has no local selftests.
- Build success strongly depends on visitor interface consistency: mismatched signatures between HIR headers and this implementation would fail at compile time.
- Runtime signals are primarily debug dumps, diagnostics, and behavior of downstream passes that traverse HIR. Regressions would likely surface as missing visitor callbacks, malformed HIR debug text, or duplicated crate items after copy assignment.
