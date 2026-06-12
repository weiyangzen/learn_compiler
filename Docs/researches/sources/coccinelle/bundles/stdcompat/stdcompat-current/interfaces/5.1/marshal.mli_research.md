# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/5.1/marshal.mli

## Purpose
This file records serialization and deserialization primitives for OCaml values. Within `stdcompat-current`, it acts as a compatibility snapshot rather than an implementation file, letting the bundle preserve the OCaml 5.1 module surface for consumers that need version-aware standard-library access.

## Important APIs/data structures
Exported types include `extern_flags =`. Representative value bindings are `to_channel : out_channel -> 'a -> extern_flags list -> unit`, `to_buffer : bytes -> int -> int -> 'a -> extern_flags list -> int`, `from_channel : in_channel -> 'a`, `from_bytes : bytes -> int -> 'a`, `from_string : string -> int -> 'a`, `header_size : int`.

## Control flow
As an `.mli` snapshot, the file is declarative rather than executable: it defines the contract that implementations and consumers must follow.

## Dependencies
The file also depends on the OCaml compiler's signature syntax because it is a captured standard-library interface rather than handwritten implementation code. It is version-scoped under `interfaces/5.1`, so downstream consumers should treat it as a compatibility snapshot for that compiler release.

## Integration points
This interface participates in the `stdcompat-current` compatibility layer by pinning one module surface for a specific OCaml release. The `tools/dump_interfaces.sh` script and `interface_dumper` utility are the obvious producers for these snapshots, so regeneration is tool-driven rather than manually maintained. The public types intentionally line up with OCaml runtime I/O primitives, which keeps call sites source-compatible with upstream standard-library code.

## Risks
Serialized data is runtime-dependent and unsafe across trust boundaries, so compatibility and security assumptions need explicit review.

## Test/build signals
There is no executable logic in this snapshot, so the main validation signal is whether downstream code type-checks against the expected OCaml release. The checked-in location under `interfaces/5.1` is itself a build signal: it implies this signature was dumped for OCaml 5.1 and should match that compiler's view of the module. Repository-local regeneration signals live in `tools/Makefile`, `tools/dump_interfaces.sh`, and `tools/interface_dumper.ml`, which together define how these files are rebuilt and compared.
