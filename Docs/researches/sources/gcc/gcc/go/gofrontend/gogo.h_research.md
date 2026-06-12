# Research: sources/gcc/gcc/go/gofrontend/gogo.h

## Purpose

`gogo.h` is the central declaration header for the gccgo frontend IR. It introduces the `Gogo` compilation-unit coordinator, the `Block`, `Function`, `Package`, and `Package_alias` containers that hold parsed Go program state, and helper data types such as `Backend_name` and `Import_init` that connect frontend names and imported package initialization metadata to later export/backend phases. Although the header spans much more than importing, it is the core contract that import code targets when it registers packages, binds imported declarations, tracks imported inline bodies, and builds package-init ordering.

## Important APIs and Data Structures

### `Backend_name`

- `Backend_name` collects up to four encoded name components plus optional prefix/suffix state.
- `set_prefix`, `set_suffix`, `append_suffix`, `add`, and `set_asm_name` distinguish between ordinary frontend names and user-specified assembler names.
- `name()`, `asm_name()`, and `optional_asm_name()` are the public translation points from frontend naming to backend-visible symbol names.
- `is_non_identifier_` tracks whether any component contains characters that require special handling during encoding.

### `Import_init` and init-order helpers

- `Import_init` records the imported package name, the imported init-function name, its legacy priority, and a `std::set<std::string>` of precursor init functions that must run first.
- `record_precursor_fcn` and `precursors()` encode graph edges for imported package initialization ordering.
- `is_dummy()` treats init names starting with `~` as transitive-import sentinels rather than callable init routines.
- `Import_init_lt`, `Import_init_set`, and `priority_compare` define deterministic orderings for sets and priority-based scheduling logic.

### `Gogo`

- `Gogo` is the top-level frontend state holder. The constructor takes `Backend*`, `Linemap*`, and machine-size parameters for `int` and pointer widths.
- Package/import-facing APIs include `read_importcfg`, `import_package`, `add_imported_package`, `register_package`, `pkgpath_symbol_for_package`, `add_import_init_fn`, `lookup_init`, `init_imports`, `finalize_methods`, and `finalize_methods_for_type`.
- Scope/binding APIs such as `lookup`, `lookup_global`, `add_named_type`, `add_dot_import_object`, and `clear_file_scope` are the hooks import code uses to surface imported names.
- Inline-import support is explicit through `add_imported_inlinable_function`, `add_imported_inline_function`, `imported_inlinable_functions_`, and `imported_inline_functions_`.
- Import configuration state is stored in `relative_import_path_`, `import_map_`, and `package_file_`.
- Imported package-init metadata is stored in `imported_init_fns_`, with `recompute_init_priorities` and `update_init_priority` declared as private maintenance helpers.
- Other visible subsystems show `Gogo`’s role as the pipeline orchestrator: lowering, type checking, escape analysis, export, write barriers, GC roots, descriptor registration, and backend naming all hang off this one object.

### `Package_alias` and `Package`

- `Package_alias` stores the import-site `Location` for an alias and counts alias-qualified uses via `note_usage()`.
- `Package` groups imported or registered package state: `pkgpath_`, `pkgpath_symbol_`, package-clause name, package-local `Bindings`, alias table, and fake-use bookkeeping.
- `Package::add_constant`, `add_type`, `add_type_declaration`, `add_variable`, and `add_function_declaration` are the mutation points used by import parsing to materialize imported declarations.
- `set_package_name`, `set_pkgpath_symbol`, `add_alias`, `note_usage`, `forget_usage`, and `clear_used` connect imported package registration to name resolution and unused-import diagnostics.

## Control Flow

The header is declarative, but the intended flow is visible from the API structure:

1. A frontend session creates one `Gogo` instance for the compilation unit and uses it to hold package identity, scopes, bindings, and backend configuration.
2. Command-line import configuration enters through `set_relative_import_path` and `read_importcfg`, populating `relative_import_path_`, `import_map_`, and `package_file_`.
3. When import code discovers a package, it calls `add_imported_package` or `register_package`, receiving a `Package` object with its own `Bindings`.
4. Imported declarations are attached to that package through `Package::add_*` methods and optionally exposed to global scope through `Gogo::add_named_type` or `Gogo::add_dot_import_object`.
5. Imported init metadata is accumulated with `add_import_init_fn`, then later scheduled and emitted via `lookup_init`, `init_imports`, `recompute_init_priorities`, and `update_init_priority`.
6. After importing, the same `Gogo` instance continues through method finalization, type checking, lowering, export, and backend code generation, which is why import code only needs to populate shared IR objects rather than manage a separate import-only graph.

## Dependencies

- Direct include: `go-linemap.h` for `Location`/`Linemap` support.
- Forward declarations reveal the major integration surface: parser/IR nodes (`Type`, `Expression`, `Statement`, `Block`, `Function`, `Named_object`), packages/bindings (`Bindings`, `Package`, `Variable`, `Label`), backend interfaces (`Backend`, `Bexpression`, `Btype`, `Bstatement`, `Bfunction`), import/export helpers (`Export`, `Import`, `Export_function_body`, `Import_function_body`), and analysis support (`Escape_context`, `Node`).
- Standard containers appear throughout: `std::vector`, `std::set`, `std::map`, `std::pair`, and project `Unordered_map`/`Unordered_set` wrappers.

## Integration Points

- `import.cc` depends on `Gogo::read_importcfg`, `add_imported_package`, `register_package`, `add_import_init_fn`, `lookup_init`, `add_unsafe_bindings`, `record_interface_type`, `finalize_methods_for_type`, and dot-import/global-binding helpers declared here.
- `export` code depends on `Import_init_set`, package metadata, and the many symbol/type naming helpers declared on `Gogo`.
- Backend lowering depends on `Backend_name`, `Block`, `Function`, and the large set of `Gogo` pipeline methods.
- Package diagnostics and unused-import analysis depend on `Package_alias` usage counts and `Package` fake-use tracking.
- Imported inline bodies integrate through `Function::set_imported_body` and the `Gogo` vectors that remember imported inline candidates.

## Risks

- `gogo.h` is a very broad contract. Changes to package/import-related fields such as `imports_`, `packages_`, `imported_init_fns_`, `import_map_`, or `package_file_` can ripple into parsing, importing, exporting, and initialization scheduling simultaneously.
- `Import_init::is_dummy()` depends on a name-prefix convention (`'~'`) rather than a typed enum, so malformed or inconsistent naming could silently misclassify init records.
- `Backend_name` has a small fixed component budget (`max_components = 4`), so new naming schemes must respect that invariant or trip assertions.
- `Package` alias and fake-use tracking is mutable state embedded in semantic package objects; misuse can cause incorrect unused-import diagnostics that are hard to localize.
- The header exposes many raw pointers (`Package*`, `Bindings*`, `Named_object*`, `Type*`, etc.) with ownership left to implementation code, so lifecycle mistakes in import/export implementations can corrupt shared IR state.

## Test/Build Signals

- The header itself is declaration-only, which keeps compile-time coupling manageable despite its breadth; build failures against this file usually indicate signature drift across many frontend subsystems.
- Import-related regression coverage should exercise `read_importcfg`, imported package registration, dot imports, imported init ordering, and imported inline-body handling because all of those behaviors are surfaced through this header.
- The explicit legacy-priority comments on `Import_init` and the dual storage of `pkgpath_` versus `pkgpath_symbol_` signal compatibility-sensitive behavior that merits golden tests across historical export/import formats.
- The heavy use of assertions (`go_assert`, `go_unreachable`) indicates that debug builds are expected to catch structural IR misuse early, especially around naming, init scheduling, and method finalization.
