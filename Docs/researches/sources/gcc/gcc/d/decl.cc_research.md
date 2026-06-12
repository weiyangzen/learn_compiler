# Research: sources/gcc/gcc/d/decl.cc

## Purpose
This file lowers DMD declaration AST nodes into GCC declarations, types, thunks, initializers, and function bodies. It is the primary bridge from semantic D symbols to object-emittable GCC trees.

## Important APIs/data structures
- `class DeclVisitor`: walks `Dsymbol` subclasses and emits module, import, aggregate, enum, variable, typeinfo, and function artifacts.
- Symbol construction helpers: `get_symbol_decl`, `declare_extern_var`, `declare_local_var`, `get_decl_tree`, `d_finish_decl`.
- Function lifecycle: `start_function`, `finish_function`.
- Aggregate helpers: `get_vtable_decl`, `aggregate_initializer_decl`, `layout_struct_initializer`, `layout_class_initializer`, `enum_initializer_decl`, `build_new_class_expr`.
- Thunk machinery: `make_thunk`, `finish_thunk`, `make_alias_for_thunk`.
- Linkage/visibility policy: `set_linkage_for_decl`, `set_visibility_for_decl`.

## Control flow
`build_decl_tree` sets source location and dispatches into `DeclVisitor`. The visitor short-circuits already-emitted nodes, runs codegen only after semantic passes are complete, and emits artifacts in dependency order: modules/imports, aggregates and their static initializers, enums, variables, then functions. `get_symbol_decl` lazily creates GCC decl nodes, merges duplicates by mangled name, decorates them with ABI and front-end metadata, and may defer full emission. Function lowering is split into `start_function`/`finish_function`, with closure setup, parameter/result materialization, NRVO mapping, `_argptr` handling, and eventual cgraph finalization. Separate helper paths emit vtables, class instances for CTFE-known class literals, and thunks for adjusted virtual dispatch.

## Dependencies
- DMD AST and semantic helpers from `aggregate.h`, `attrib.h`, `cond.h`, `ctfe.h`, `declaration.h`, `enum.h`, `template.h`, `typinf.h`, and related headers.
- GCC declaration/codegen infrastructure from `tree.h`, `cgraph.h`, `symtab-thunks.h`, `stor-layout.h`, `debug.h`, `varasm.h`, `tree-nested.h`, and more.
- D GCC-side contracts from `d-tree.h` and `d-target.h`.

## Integration points
- Central consumer of `d-tree.h` APIs and producer of GCC `DECL` nodes used by the rest of the compiler.
- Interacts with module registration (`register_module_decl`), import debug hooks, intrinsic recognition, closure/frame creation, and runtime/vtable emission.
- Encodes target-sensitive decisions indirectly through `targetdm`, `target.cpp`, and layout helpers.

## Risks
- This file mixes lazy symbol creation, semantic completion, and final emission; ordering mistakes can cause duplicate definitions, missing bodies, or incorrect placeholders.
- Nested functions, closures, and non-local `this` reconstruction are particularly fragile because they combine front-end and GCC nested-function models.
- Linkage merging by mangled name can hide bugs until multiply-defined or ODR-like situations occur.

## Test/build signals
- The strongest signal is successful end-to-end D compilation, especially nested functions, templates, aggregates, vtables, CTFE-backed initializers, and mixed visibility/linkage cases.
- Failures often appear as ICEs in declaration lowering, missing symbols at link time, wrong debug imports, or miscompiled thunks and closures.
