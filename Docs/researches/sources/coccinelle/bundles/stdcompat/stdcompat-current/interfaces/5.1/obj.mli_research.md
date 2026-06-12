# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/5.1/obj.mli

## Purpose
This file records low-level runtime object inspection and representation access. Within `stdcompat-current`, it acts as a compatibility snapshot rather than an implementation file, letting the bundle preserve the OCaml 5.1 module surface for consumers that need version-aware standard-library access.

## Important APIs/data structures
Exported types include `t`, `raw_data = nativeint`, `t = extension_constructor`, `obj_t = t`. Nested module surface includes `module Closure :`, `module Extension_constructor :`, `module Ephemeron :`. Representative value bindings are `is_block : t -> bool`, `double_field : t -> int -> float`, `set_double_field : t -> int -> float -> unit`, `first_non_constant_constructor_tag : int`, `last_non_constant_constructor_tag : int`, `forcing_tag : int`.

## Control flow
As an `.mli` snapshot, the file is declarative rather than executable: it defines the contract that implementations and consumers must follow. Functor and nested-module exports also add a compile-time control path where users instantiate specialized modules before invoking runtime operations.

## Dependencies
Cross-module type references mention `Int32`. The file also depends on the OCaml compiler's signature syntax because it is a captured standard-library interface rather than handwritten implementation code. It is version-scoped under `interfaces/5.1`, so downstream consumers should treat it as a compatibility snapshot for that compiler release.

## Integration points
This interface participates in the `stdcompat-current` compatibility layer by pinning one module surface for a specific OCaml release. The `tools/dump_interfaces.sh` script and `interface_dumper` utility are the obvious producers for these snapshots, so regeneration is tool-driven rather than manually maintained. Functor exports and nested signatures make this file an integration hub for callers that need compile-time specialization, not just runtime linking.

## Risks
This module exposes raw runtime representations, so misuse can violate type safety and make downstream crashes hard to debug.

## Test/build signals
There is no executable logic in this snapshot, so the main validation signal is whether downstream code type-checks against the expected OCaml release. The checked-in location under `interfaces/5.1` is itself a build signal: it implies this signature was dumped for OCaml 5.1 and should match that compiler's view of the module. Repository-local regeneration signals live in `tools/Makefile`, `tools/dump_interfaces.sh`, and `tools/interface_dumper.ml`, which together define how these files are rebuilt and compared.
