# Research: sources/gcc/gcc/d/d-tree.h

## Purpose
This is the central D-to-GCC codegen header. It defines the D front end's GCC-side language-specific tree metadata, global built-in tree nodes, per-function state, and the public codegen helper API used across declaration lowering, expression lowering, type building, imports, intrinsics, and modules.

## Important APIs/data structures
- Scope/control structures: `binding_level`, `d_label_use_entry`, `d_label_entry`.
- Per-function state: `language_function` with `function`, `module`, `static_chain`, statement stack, destructor tracking, and label table.
- Per-declaration metadata: `lang_decl` fields for frame slots, NRVO target, thunk chains, intrinsic code, and frame info.
- Per-type metadata: `lang_type`.
- Language tree extensions/macros such as `TYPE_SHARED`, `TYPE_DYNAMIC_ARRAY`, `TYPE_DELEGATE`, `DECL_INSTANTIATED`, `DECL_IN_UNITTEST_CONDITION_P`, `FRAMEINFO_*`.
- Global tree table `d_global_trees[DTI_MAX]` exposing D primitive and helper GCC nodes.
- Large extern API surface: `build_integer_cst`, `build_expr`, `build_closure`, `get_symbol_decl`, `set_linkage_for_decl`, `build_module_tree`, and many others.

## Control flow
The header is mostly declarative, but it defines the data model that all GCC-side D lowering follows. Front-end AST nodes are attached to GCC `tree` nodes through `lang_decl` and `lang_type`; per-function lowering uses `language_function`; nested-scope and label correctness rely on `binding_level` and label tables; and most implementation files call the exported helper routines declared here to progressively turn DMD AST into GCC trees and then gimplified code.

## Dependencies
- Forward declarations for DMD AST classes to avoid heavy includes.
- GCC tree infrastructure and garbage-collection annotations (`GTY`).
- Other D GCC-side source files implementing the declared functions: `decl.cc`, `expr.cc`, `d-codegen.cc`, `modules.cc`, `imports.cc`, `runtime.cc`, and more.

## Integration points
- `decl.cc` depends on this header for symbol creation, closure metadata, NRVO bookkeeping, and linkage/visibility helpers.
- `d-target.cc` uses its constants/build helpers to answer target traits.
- Any file lowering D AST to GCC IR depends on the contracts in this header.

## Risks
- This header is a high-coupling point: changing flag meanings or metadata layout can break multiple lowering stages at once.
- Many declarations are cross-file contracts rather than self-checking APIs; mismatches can compile but fail at runtime or during gimplification.
- The front end uses `GTY((skip))` for DMD AST pointers, so lifetime assumptions between GCC GC and front-end allocations are delicate.

## Test/build signals
- Full D front-end compilation is the main build signal because most GCC-side lowering files include this header.
- Regressions surface widely: bad debug info, closure bugs, label-scope errors, broken built-ins, type-layout failures, or internal compiler errors during tree/gimple passes.
