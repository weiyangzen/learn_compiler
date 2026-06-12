# Research: sources/gcc/gcc/rust/metadata/rust-export-metadata.cc

## Purpose
This file implements metadata export for public Rust crate interfaces. It walks public HIR items, reconstructs exportable AST text for traits, functions, and macros, computes an MD5 checksum over that interface buffer, and writes the result either into the object file export section or into a standalone `.rox` metadata file.

## Important APIs/data structures
- `extension_path = ".rox"` defines the standalone metadata extension.
- `ExportContext` holds `Analysis::Mappings&`, a module scope stack, and `public_interface_buffer`.
- `emit_trait`, `emit_function`, and `emit_macro` are the core serialization routines.
- `PublicInterface` provides the main API: `Export`, `ExportTo`, `is_crate_public`, and `expected_metadata_filename`.
- Local visitor `ExportVisItems : HIR::HIRVisItemVisitor` selects which visible HIR items are actually serialized.
- Serialization format uses `Metadata::kMagicHeader`, a 16-byte MD5, delimiter bytes `kSzDelim`, the crate name, the decimal buffer size, and the interface contents.

## Control flow
- `PublicInterface::Export` and `ExportTo` construct a temporary exporter, gather data, then choose object-file or standalone-file emission.
- `gather_export_data()` iterates `crate.get_items()`, filters to `BaseKind::VIS_ITEM`, checks `is_crate_public()`, and dispatches through `ExportVisItems`.
- `emit_trait()` and `emit_function()` map HIR nodes back to AST items via `Analysis::Mappings`, then reuse `AST::Dump` to serialize source-like declarations.
- `emit_function()` special-cases non-generic functions by wrapping them in a synthetic `AST::ExternBlock`, allowing downstream crates to link against declarations without needing full function bodies.
- `write_to_object_file()` and `write_to_path()` both build the same payload layout, but one routes through `rust_write_export_data` and the other uses `fopen`/`fwrite`.

## Dependencies
- Depends on HIR node definitions and visitor interfaces, AST dumping, ABI naming, macro/item AST types, object export hooks, `md5.h`, and global `Analysis::Mappings`.
- Uses GCC/path utilities such as `lbasename`, `errno`, and `xstrerror`.

## Integration points
- Consumes HIR produced by earlier frontend stages and AST mappings preserved during lowering.
- Produces metadata consumed later by import code in `rust-extern-crate.cc` and `rust-imports.cc`.
- Object-file export hooks tie this pass into the compiler backend/emission pipeline.
- Exported macros come from `mappings.get_exported_macros()`, linking metadata export to macro registration infrastructure.

## Risks
- `is_crate_public()` currently only treats plain `pub` without a path as exportable and explicitly notes `pub(crate)`/restricted visibility as unfinished, so metadata visibility semantics are incomplete.
- `emit_function()` relies on AST downcasts and synthetic extern-block wrapping; any mismatch between HIR and AST assumptions can corrupt exported signatures.
- The format is custom and lightly delimited. Reader and writer must stay perfectly aligned on header, checksum, crate-name, and size encoding.

## Test/build signals
- There are no local tests in this file.
- Build-time consistency depends on HIR visitor signatures, AST dump APIs, and object-export hooks.
- Runtime signals include creation of `.rox` files with the expected crate name, successful downstream imports, and diagnostics when output paths or file writes are invalid.
