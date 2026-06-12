# Research: sources/gcc/gcc/ada/gcc-interface/gigi.h

## Purpose

`gigi.h` is the central public interface for the GNAT-to-GCC tree translation layer. It exposes the back-end entry point (`gigi`), the tree-construction and lowering helpers used across Ada GCC interface modules, language-specific data structures and enums, target-query hooks shared with Ada code, and global state that binds GNAT front-end entities to GCC `tree` nodes.

## Important APIs/data structures

- Translation entry points:
  - `gigi(...)` initializes back-end access to GNAT tables and drives code generation.
  - `gnat_to_gnu`, `gnat_to_gnu_external`, `gnat_to_gnu_entity`, `gnat_to_gnu_type`, `process_type` map GNAT nodes/entities into GCC trees and types.
- Statement-group API:
  - `start_stmt_group`, `add_stmt`, `add_stmt_force`, `add_stmt_with_node`, `end_stmt_group`, `set_block_for_group`, `add_decl_expr`.
  These form a mini builder API for accumulating Ada-generated GCC statement trees.
- Type/layout helpers:
  - `build_template_type`, `make_aligning_type`, `make_packable_type`, `make_type_from_size`, `maybe_pad_type`, `relate_alias_sets`, `annotate_object`, `rm_size`.
  These are the core representation-building hooks for Ada layout rules, packed objects, aliasing, and RM-size tracking.
- Declaration/type creation helpers:
  - `create_type_decl`, `create_var_decl`, `create_field_decl`, `create_subprog_decl`, `finish_record_type`, `finish_subprog_decl`, `begin_subprog_body`, `end_subprog_body`.
  These wrap raw GCC tree creation with Ada-specific conventions, naming, debug, and attribute processing.
- Expression/runtime helpers:
  - `convert`, `unchecked_convert`, `build_binary_op`, `build_call_n_expr`, `build_call_raise*`, `build_allocator`, `build_atomic_load/store`, `gnat_save_expr`, `gnat_stabilize_reference`.
- Cross-language bookkeeping:
  - `save_gnu_tree`, `get_gnu_tree`, `present_gnu_tree`, `make_dummy_type`, `update_profiles_with`.
- Target/ABI query hooks exposed to Ada code:
  - `get_target_*` functions and `enumerate_modes`.
- Global tables and metadata:
  - `struct File_Info_Type` mirrors `Call_Back_End`.
  - `enum attrib_type` and `struct attrib` model internal attribute lists.
  - `enum standard_datatypes` indexes `gnat_std_decls`.
  - `enum exception_info_kind` classifies raise-site payload formats.
  - `enum inline_status_t` controls generated inline policy.
  - `gnat_std_decls`, `gnat_raise_decls`, `gnat_raise_decls_ext` hold canonical GCC nodes for runtime hooks and standard entities.
  - `force_global`, `double_float_alignment`, `double_scalar_alignment`, `fp_arith_may_widen`, `type_annotate_only`, `max_gnat_nodes` expose shared compiler state.

## Control flow

At a high level, the header describes a staged lowering pipeline:

1. The Ada front end prepares parse/analyze tables and invokes `gigi(...)` with raw node, entity, string, list, and file metadata buffers.
2. Translation helpers such as `gnat_to_gnu*` and `process_type` lazily create GCC declarations, types, and expressions for GNAT entities.
3. During lowering, code-generation helpers accumulate statements with the statement-group API and create trees for calls, conversions, allocators, atomic operations, and exception raises.
4. Declaration finalization helpers emit complete GCC nodes for records, subprograms, and global declarations.
5. Shared target-query APIs feed Ada-side decisions about size, alignment, endianness, and supported machine modes.

The file itself has no implementations, but its function families reveal the boundaries between front-end AST interpretation, GCC tree construction, and final emission.

## Dependencies

- GCC middle-end data structures such as `tree`, `machine_mode`, `gimple_seq`, `location_t`, alias sets, and target hooks.
- GNAT front-end node/entity types such as `Node_Id`, `Entity_Id`, `Source_Ptr`, `Nat`, `Pos`, and the front-end tables passed into `gigi`.
- Runtime exception and allocation support reflected by the standard-decls table and raise helpers.
- Companion implementation units such as `decl.cc`, `trans.cc`, `utils.cc`, `misc.cc`, and `targtyps.cc`, which are named directly in comments or implied by the function groups.

## Integration points

- `misc.cc` consumes this header to register Ada language hooks and export target-query functions.
- Ada-side packages call the `extern "C"` target query APIs and drive the main `gigi(...)` entry point.
- Multiple GCC Ada interface source files depend on these declarations to share one model for declaration creation, type representation, lowering, and diagnostics.
- Debug generation, exception support, and allocator/runtime integration all route through nodes declared here, especially via `gnat_std_decls` and `gnat_raise_decls`.

## Risks

- This is a very broad header with many shared globals, so interface drift can cause subtle cross-module failures rather than localized compile errors.
- Several comments explicitly require synchronization with Ada or back-end code, such as `File_Info_Type` matching `Call_Back_End`; mismatch would corrupt cross-language table interpretation.
- The API surface mixes low-level GCC tree invariants with Ada semantic invariants. Incorrect use can produce malformed trees, bad debug info, or ABI-incompatible layouts.
- Many helpers operate on incomplete, dummy, padded, or unconstrained types. Those representation states are powerful but easy to misuse if callers skip the expected finalize/update steps.

## Test/build signals

- Compile-time signal: because `gigi.h` is included across the Ada GCC interface, signature or enum changes should trigger broad recompilation fallout quickly.
- Link-time signal: unresolved standard runtime declarations or mismatched `extern "C"` target-query hooks will appear when connecting Ada front-end code to the GCC back end.
- Behavioral signal: layout, aliasing, debug info, EH, and calling-convention regressions are all traceable to APIs declared here, so this header sits on paths exercised by Ada code generation and GCC bootstrap tests.
