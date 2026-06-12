# Research: sources/cmake/Modules/BundleUtilities.cmake

## Purpose
`BundleUtilities.cmake` is an install-time packaging helper for turning an application bundle or standalone executable tree into a relocatable, self-contained deliverable. It copies dependent libraries and frameworks into the bundle, rewrites references where needed, and then verifies that no unresolved external runtime dependencies remain.

## Important APIs/Data Structures
- `fixup_bundle(app libs dirs [IGNORE_ITEM ...])`: main entry point; orchestrates discovery, copying/linking, fixup, cleanup, and verification.
- `get_bundle_keys(...)`: builds a key-indexed dependency graph for executables, plugins, and their prerequisites.
- `set_bundle_key_values(...)`: records per-item metadata in dynamic variables such as `<key>_RESOLVED_ITEM`, `<key>_EMBEDDED_ITEM`, `<key>_COPYFLAG`, and `<key>_RPATHS`.
- `copy_resolved_item_into_bundle`, `copy_resolved_framework_into_bundle`, `link_resolved_item_into_bundle`: materialize dependencies inside the bundle.
- `fixup_bundle_item(...)`: on Apple platforms, applies `install_name_tool` changes to ids, dependent install names, and removable rpaths.
- `verify_bundle_prerequisites(...)`, `verify_app(...)`: post-pass validation.

## Control Flow
- Module load is guarded against configure-time inclusion via policy `CMP0080`; intended use is from `install(CODE)` or `install(SCRIPT)`.
- `fixup_bundle` resolves the bundle root and main executable, then calls `get_bundle_keys` to scan all executables plus explicit plugin libraries.
- `get_bundle_keys` repeatedly resolves prerequisites with `GetPrerequisites.cmake`, computes embedded destinations, and deduplicates items through filename-derived keys.
- Copy phase preserves either copies or symlink structure depending on `_COPYFLAG`.
- Fixup phase is Apple-specific; other platforms mostly rely on copying plus rpath stripping.
- Verification scans all executables again and fails if any prerequisite is outside the bundle or system set.

## Dependencies
- Includes `GetPrerequisites.cmake` and uses helpers like `get_prerequisites`, `gp_resolve_item`, `gp_item_default_embedded_path`, and `gp_file_type`.
- Uses host tools such as `find`, `otool`, `install_name_tool`, and `cmake -E` subcommands.
- Uses `file(READ_ELF ...)` on non-Apple Unix to inspect `RPATH`/`RUNPATH`.

## Integration Points
- Consumes `BU_CHMOD_BUNDLE_ITEMS` and `BU_COPY_FULL_FRAMEWORK_CONTENTS` feature flags.
- Relies on `_CMAKE_TOOLCHAIN_LOCATION` when searching `install_name_tool`.
- Works with install rules that already placed plugins or copied bundles into final locations.

## Risks
- Keying by basename with dots replaced by underscores can collide for unrelated files with the same name.
- `verify_bundle_symlinks` is currently a stub, so verification coverage is incomplete for symlink escape cases.
- Apple fixup is strict about files already being inside the bundle and will hard-fail if paths are wrong.
- Framework handling contains compatibility heuristics for older layouts and may still miss unusual vendor packaging.

## Test/Build Signals
- Frequent `message(STATUS ...)` logging exposes discovery, copy, and fixup progress.
- Hard failures come from `message(FATAL_ERROR ...)` for invalid bundles, failed tool execution, or unresolved prerequisites.
- Success is signaled by `verify_app` completing after prerequisite verification reports the bundle as self-contained.
