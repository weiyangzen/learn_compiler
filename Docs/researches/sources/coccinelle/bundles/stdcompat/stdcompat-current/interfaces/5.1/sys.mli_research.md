# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/5.1/sys.mli

## Purpose
This file records runtime system signals, OS interaction, and process-environment probes. Within `stdcompat-current`, it acts as a compatibility snapshot rather than an implementation file, letting the bundle preserve the OCaml 5.1 module surface for consumers that need version-aware standard-library access.

## Important APIs/data structures
Exported types include `backend_type =`, `signal_behavior =`, `extra_prefix =`, `extra_info = (extra_prefix * string)`. Nested module surface includes `module Immediate64 :`, `module type Non_immediate = sig type t end`, `module type Immediate = sig type t[@@immediate ] end`, `module Make :`. Representative value bindings are `executable_name : string`, `getenv_opt : string -> string option`, `interactive : bool ref`, `os_type : string`, `backend_type : backend_type`, `unix : bool`. Declared exceptions include `Break`.

## Control flow
As an `.mli` snapshot, the file is declarative rather than executable: it defines the contract that implementations and consumers must follow. Functor and nested-module exports also add a compile-time control path where users instantiate specialized modules before invoking runtime operations.

## Dependencies
The file also depends on the OCaml compiler's signature syntax because it is a captured standard-library interface rather than handwritten implementation code. It is version-scoped under `interfaces/5.1`, so downstream consumers should treat it as a compatibility snapshot for that compiler release.

## Integration points
This interface participates in the `stdcompat-current` compatibility layer by pinning one module surface for a specific OCaml release. The `tools/dump_interfaces.sh` script and `interface_dumper` utility are the obvious producers for these snapshots, so regeneration is tool-driven rather than manually maintained. Functor exports and nested signatures make this file an integration hub for callers that need compile-time specialization, not just runtime linking.

## Risks
Environment and OS probing are platform-sensitive and can behave differently across sandboxed or non-Unix targets.

## Test/build signals
There is no executable logic in this snapshot, so the main validation signal is whether downstream code type-checks against the expected OCaml release. The checked-in location under `interfaces/5.1` is itself a build signal: it implies this signature was dumped for OCaml 5.1 and should match that compiler's view of the module. Repository-local regeneration signals live in `tools/Makefile`, `tools/dump_interfaces.sh`, and `tools/interface_dumper.ml`, which together define how these files are rebuilt and compared.
