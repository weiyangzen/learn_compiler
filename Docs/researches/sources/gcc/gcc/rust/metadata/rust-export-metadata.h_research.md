# Research: sources/gcc/gcc/rust/metadata/rust-export-metadata.h

## Purpose
This header declares the Rust metadata export interfaces and the on-disk/on-object framing constants used by both exporters and importers.

## Important APIs/data structures
- `kMagicHeader` is the four-byte metadata signature `GRST`.
- `kSzDelim` is the single-byte field delimiter `$`.
- `ExportContext` owns the working state while serializing a public interface: `Analysis::Mappings& mappings`, a `module_stack`, and `public_interface_buffer`.
- `ExportContext` public methods are `push_module_scope`, `pop_module_scope`, `emit_trait`, `emit_function`, `emit_macro`, and `get_interface_buffer`.
- `PublicInterface` is the higher-level façade with static entry points `Export`, `ExportTo`, `is_crate_public`, and `expected_metadata_filename`, plus protected/private helpers for data gathering and writing.

## Control flow
- The header defines the export pipeline shape but not the behavior. A crate is wrapped in `PublicInterface`, data is gathered into an `ExportContext`, and then emitted to either the current object or a chosen path.
- Visibility decisions are made through `is_crate_public`, allowing callers to keep the filtering policy centralized.

## Dependencies
- Includes `rust-system.h`, forward declarations for HIR full nodes, and `rust-hir-map.h` for `Analysis::Mappings`.
- Depends on AST macro declarations in implementation files rather than directly here.

## Integration points
- Import readers include this header to reuse `kMagicHeader` and `kSzDelim`, ensuring format agreement.
- Frontend passes calling metadata export only need the small API surface declared here.
- HIR crate ownership stays external; `PublicInterface` operates on a referenced `HIR::Crate`.

## Risks
- The format constants are effectively ABI for metadata files. Any change requires synchronized reader updates.
- `ExportContext` exposes module-scope push/pop operations, but the current implementation primarily serializes top-level public items. Unused scope tracking can drift from intended future behavior.

## Test/build signals
- Build-time signal is strong because exporter and importer code share these declarations.
- Runtime validation is indirect: successful metadata production and consumption prove the constants and interfaces remained in sync.
