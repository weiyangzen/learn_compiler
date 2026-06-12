# Research: sources/gcc/gcc/rust/metadata/rust-extern-crate.h

## Purpose
This header declares `Imports::ExternCrate`, the small data-and-parser object used to represent one external crate’s imported metadata and procedural macros.

## Important APIs/data structures
- Stores an optional `std::reference_wrapper<Import::Stream>` for deferred metadata loading.
- Stores `std::vector<ProcMacro::Procmacro> proc_macros`, `std::string crate_name`, and `std::string metadata_buffer`.
- Public API consists of the two constructors, destructor, `ok()`, `load(location_t)`, accessors for crate name and metadata, mutable proc-macro access, and static helper `string_to_int(...)`.

## Control flow
- The type supports two modes:
  - stream-backed mode, where `load()` parses metadata into the stored strings;
  - explicit-name mode, where the object is prepopulated for macro-only imports or pre-decoded data paths.
- `ok()` and `load()` are meaningful only when a backing stream is present.

## Dependencies
- Includes `rust-system.h`, `rust-imports.h`, and `optional.h`.
- Depends on import-stream abstractions and proc-macro type declarations from the broader import subsystem.

## Integration points
- Higher-level import logic can hand an `Import::Stream` plus discovered proc macros into this object and then treat the result as the imported crate record.
- Metadata consumers use `get_metadata()` and `get_crate_name()` after successful `load()`.

## Risks
- The optional stream design makes misuse possible if callers do not respect which constructor was used.
- Returning a mutable reference from `get_proc_macros()` allows downstream mutation of imported macro lists without encapsulation.

## Test/build signals
- Build-time interface consistency with `rust-imports.h` and proc-macro definitions is the main signal.
- Runtime validation comes from successful metadata imports and correct macro propagation in downstream import logic.
