# Research: sources/gcc/gcc/cp/cp-lang.cc

## Purpose

`cp-lang.cc` defines the C++-specific portion of GCC's `lang_hooks` table. It is the thin language-adapter layer that binds the generic driver and middle end to C++ frontend behavior that is not shared with ObjC++.

## Important APIs/Data Structures

- `struct lang_hooks lang_hooks = LANG_HOOKS_INITIALIZER;`: publishes the frontend hook table instance.
- `c_family_register_lang_features()`: registers C++ feature names for `__has_feature` / `__has_extension` by delegating to shared C++ feature registration.
- `objcp_tsubst_expr(...)`: ObjC++ substitution stub; returns `NULL_TREE` in pure C++.
- `cxx_dwarf_name(tree t, int verbosity)`: emits C++-aware DWARF names while suppressing anonymous declarations.
- `cp_classify_record(tree type)`: maps C++ record declarations to `RECORD_IS_CLASS` vs `RECORD_IS_STRUCT`.
- `cp_eh_personality()`: lazily creates and caches the `gxx` exception personality function.
- `get_template_innermost_arguments_folded` and `get_template_argument_pack_elems_folded`: adapt template-argument retrieval for debug consumers by folding C++-specific constants.
- `cxx_enum_underlying_base_type(const_tree type)`: computes the backend-facing underlying integral type for enums, respecting fixed-vs-nonfixed underlying types.
- `cxx_omp_get_decl_init` and `cxx_omp_finish_decl_inits`: expose dynamic/static initializers to OpenMP lowering and release the initializer map afterward.
- `cp_get_sarif_source_language`: returns the SARIF source-language identifier `"cplusplus"`.

## Control Flow

The file is mostly declarative:

- It sets `LANG_HOOKS_*` macros before instantiating `lang_hooks`, selecting C++ implementations for record classification, generic-parameter inspection, DWARF naming, exception handling, preprocessing hooks, OpenMP initialization hooks, SARIF metadata, and optional selftests.
- Runtime behavior then flows through the generic GCC driver calling those hooks.

For the executable routines:

- `c_family_register_lang_features()` is called by the C-family support layer and forwards to `cp_register_features()`.
- `cxx_dwarf_name()` either returns `NULL` for anonymous declarations, a fully decorated name for high verbosity, or defers to the regular C++ DWARF naming helper.
- Template-argument folding helpers call `fold_cplus_constants`, which scans vectors for C++-specific constants such as `PTRMEM_CST` and only allocates a replacement vector if folding is actually needed.
- `cp_eh_personality()` lazily initializes a static cache, so later callers reuse the same personality decl.
- `cxx_omp_get_decl_init()` prefers `DECL_INITIAL`, otherwise checks the `dynamic_initializers` map; `cxx_omp_finish_decl_inits()` nulls that map to make the memory reclaimable.

## Dependencies

- Includes `cp-tree.h` for C++ decl/type inspection and template APIs.
- Depends on shared langhook infrastructure via `langhooks.h` and `langhooks-def.h`.
- Imports shared C++/ObjC++ hook macros and declarations from `cp-objcp-common.h`.
- Uses backend/shared helpers for DWARF strings, exception personality creation, module preprocessing hooks, SARIF output, and OpenMP initializer tracking.

## Integration Points

- This file is the integration point that publishes the C++ frontend to the rest of GCC through `lang_hooks`.
- It complements `cp-objcp-common.h`/`.cc`: common hooks are shared there, while this file fills the remaining C++-only hook slots.
- Debug info generation uses its template-argument folding helpers and `cxx_dwarf_name`.
- Module preprocessing enters here through the `LANG_HOOKS_PREPROCESS_*` assignments.
- OpenMP lowering uses the decl-initializer hooks exposed here.
- Selftest execution, when enabled under `CHECKING_P`, extends shared C-family tests with `cp_pt_cc_tests()` and `cp_tree_cc_tests()`.

## Risks

- This file is compact but high leverage: an incorrect hook assignment can redirect large areas of frontend behavior without any local compile error.
- The debug-name and template-argument folding helpers sit on a boundary between frontend trees and debug emitters; under-folding can leak C++-specific nodes downstream, while over-folding can distort emitted debug info.
- `cxx_omp_get_decl_init` relies on the global `dynamic_initializers` map existing at the right phase; lifecycle mismatches would surface as missing initializers rather than obvious crashes.
- `objcp_tsubst_expr` is intentionally a C++ stub, so C++/ObjC++ divergence must remain coordinated with the ObjC++ implementation elsewhere.

## Test/Build Signals

- The file contains explicit `CHECKING_P` selftest wiring, which is a direct build/test signal that this unit participates in compiler selftests.
- Hook assignments touch DWARF names, exception personality selection, modules preprocessing, OpenMP initialization, and SARIF metadata, so regression coverage should be cross-cutting rather than unit-local.
- The template-argument folding helpers are especially relevant to debug-info tests because they normalize `PTRMEM_CST` and related constants before emission.
