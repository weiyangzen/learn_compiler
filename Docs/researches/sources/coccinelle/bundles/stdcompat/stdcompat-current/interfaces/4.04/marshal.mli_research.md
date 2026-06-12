# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.04/marshal.mli

## Purpose
This file is the OCaml 4.04 stdcompat signature snapshot for `Marshal`. Defines binary serialization and deserialization of OCaml values to strings, bytes, or channels. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 1 type declarations, 8 values, 2 externals, 0 exceptions, and 0 module/module-type declarations.
- Key declared types: `extern_flags`.
- Key callable entry points: `to_channel`, `to_buffer`, `from_channel`, `from_bytes`, `from_string`, `header_size`, `data_size`, `total_size`, `to_bytes`, and `to_string`.

## Control Flow
Values move through `to_*` serializers with explicit flags and then back through `from_*` readers, with control flow split between in-memory buffers and channels.

## Dependencies
- signature-visible dependencies stay mostly within core builtin/stdlib types. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with persistence layers, IPC, caches, and runtime state snapshotting, but only where both ends share OCaml value compatibility assumptions.

## Risks
Serialized values are runtime-specific and unsafe to trust across versions or untrusted inputs; portability and type-safety guarantees are intentionally weak.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Marshal` signature for the `4.04` directory.
- Surface metrics for regression spotting: 1 type declarations, 8 values, 2 externals, 0 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: externals present, no deprecation attributes in this snapshot, and no nested functor/module abstractions exposed.
