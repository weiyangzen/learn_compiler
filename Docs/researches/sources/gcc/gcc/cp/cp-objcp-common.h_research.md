# Research: sources/gcc/gcc/cp/cp-objcp-common.h

## Purpose

`cp-objcp-common.h` is the shared langhook configuration header for the C++ and ObjC++ frontends. It declares the common hook implementations and maps a large set of `LANG_HOOKS_*` macro slots to C++/ObjC++ shared functions, shared C-family helpers, and common attribute tables.

## Important APIs/Data Structures

- Function declarations for shared hook implementations:
  - `cp_get_debug_type`
  - `objcp_tsubst_expr`
  - `cp_decl_dwarf_attribute`
  - `cp_type_dwarf_attribute`
  - `cp_common_init_ts`
  - `cp_unit_size_without_reusable_padding`
  - `cp_classtype_as_base`
  - `cp_get_global_decls`
  - `cp_pushdecl`
  - `cp_register_dumps`
  - `cp_register_features`
  - `cp_handle_option`
  - `cxx_make_type_hook`
  - `cxx_simulate_enum_decl`
  - `cxx_simulate_record_decl`
- `cp_objcp_attribute_table[]`: static array of scoped attribute-spec tables combining standard, GNU, Clang, format, and internal attributes.
- A large set of `#define LANG_HOOKS_* ...` macro bindings that establish shared behavior for:
  - frontend lifecycle;
  - diagnostics;
  - parsing/options;
  - declaration/type printing;
  - builtin/type creation;
  - tree dumping/inlining;
  - OpenMP behavior;
  - exception handling;
  - decl-scope access;
  - debug and DWARF hooks.

## Control Flow

This header has no runtime control flow. Its effect is preprocessor-time configuration:

- It undefines inherited default `LANG_HOOKS_*` macros.
- It replaces them with the C++/ObjC++ shared implementations or shared C-family helpers.
- Translation units such as `cp-lang.cc` and ObjC++ equivalents include this header before instantiating `LANG_HOOKS_INITIALIZER`, causing the configured hook set to be baked into their `lang_hooks` tables.

The attribute table is similarly declarative: it aggregates the attribute namespaces/scopes that the shared frontends accept.

## Dependencies

- Depends on many declarations from the C++ frontend and C-family support code even though it includes none directly in this header fragment; it assumes inclusion from translation units that already have the necessary GCC frontend context.
- Relies on common attribute-table symbols such as `std_attribute_table`, `cxx_gnu_attribute_table`, `c_common_gnu_attribute_table`, and `internal_attribute_table`.
- Binds hooks to implementations from both shared C-family code and C++-specific sources like `cp-objcp-common.cc`, `cp-gimplify.cc`, and other C++ frontend files.

## Integration Points

- This is the compile-time glue layer between GCC's generic langhook mechanism and the shared C++/ObjC++ implementation set.
- `cp-lang.cc` uses it as the common baseline, then adds the remaining C++-only hooks.
- ObjC++ uses the same header to inherit the shared behavior while overriding its own frontend-specific pieces elsewhere.
- The header explicitly points `LANG_HOOKS_GIMPLIFY_EXPR` at `cp_gimplify_expr`, connecting `cp-gimplify.cc` into the hook table.
- It also publishes the shared attribute table that affects parsing and semantic acceptance of attributes in both frontends.

## Risks

- Macro-based configuration is fragile: ordering matters, missing `#undef`s matter, and incorrect bindings are hard to discover by inspection because the failure mode is often behavior drift rather than compile failure.
- This header couples many independently evolving subsystems. A function signature change in any bound hook can break langhook initialization or silently pick up the wrong overload if not kept synchronized.
- The attribute-table aggregation determines which attributes are recognized in both C++ and ObjC++; accidental removal or reordering can change user-visible parsing and diagnostics.
- Because this file routes `LANG_HOOKS_GIMPLIFY_EXPR`, OpenMP hooks, DWARF hooks, and decl-scope hooks, mistakes propagate deep into later compilation phases.

## Test/Build Signals

- The strongest signal is successful compilation and initialization of the C++ and ObjC++ `lang_hooks` objects.
- Broad frontend regression suites are relevant because this header configures many cross-cutting behaviors at once.
- Attribute parsing tests, OpenMP lowering tests, gimplification tests, and debug-info tests all indirectly validate that the hook wiring here is correct.
