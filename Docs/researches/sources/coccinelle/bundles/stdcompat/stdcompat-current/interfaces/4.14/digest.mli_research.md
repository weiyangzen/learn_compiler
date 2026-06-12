# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.14/digest.mli

## Purpose
Exposes digest/hash creation, channel/string helpers, and hexadecimal conversion for stable content fingerprints.

The signature declares 1 type definition(s), 0 exception(s), 0 nested module or module-type item(s), 12 value/external entry point(s), and 1 explicit runtime primitive binding(s).

## Important APIs/Data Structures
- `compare` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `equal` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `string` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `bytes` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `substring` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `subbytes` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `channel` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- `file` is part of the exposed contract and shapes how callers construct, inspect, traverse, or integrate this module.
- Key exposed type forms include `type t`.
- The file exposes 1 `external` binding(s), signaling direct coupling to runtime primitives or C-backed support rather than pure signature-level code alone.

## Control Flow
Digest routines either consume complete in-memory payloads or pull bytes from channels/files, then return a compact fingerprint representation.

## Dependencies
- Channel IO types (`in_channel`/`out_channel`)
- `bytes` buffers for mutable binary/text payloads
- Stdlib runtime types and compiler-version compatibility wiring implied by the `stdcompat-current/interfaces/<version>` path.

## Integration Points
- This file is a version-pinned interface snapshot for OCaml `4.14` inside `stdcompat`, so downstream compatibility code can select the right standard-library surface for that compiler release.

## Risks
- Digests are good integrity markers but are not interchangeable with modern cryptographic authentication guarantees.
- Channel-based helpers depend on deterministic input reading and file handling.

## Test/Build Signals
- The interface path itself is a build signal: `interfaces/4.14/digest.mli` is a compiler-version snapshot that must stay synchronized with the OCaml `4.14` surface expected by `stdcompat`.
- `digest.mli` exposes `external` declarations, so successful builds depend on matching runtime/compiler support for those primitives.
- No inline tests, dune stanzas, or comments appear in this source file; verification has to come from builds and consumers that type-check against the declared signatures.
