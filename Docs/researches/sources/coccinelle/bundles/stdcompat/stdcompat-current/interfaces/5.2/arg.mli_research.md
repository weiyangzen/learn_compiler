# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/5.2/arg.mli

## Purpose
This file records command-line option specifications, parsing, and usage output. Within `stdcompat-current`, it acts as a compatibility snapshot rather than an implementation file, letting the bundle preserve the OCaml 5.2 module surface for consumers that need version-aware standard-library access.

## Important APIs/data structures
Exported types include `spec =`, `key = string`, `doc = string`, `usage_msg = string`. Representative value bindings are `parse : (key * spec * doc) list -> anon_fun -> usage_msg -> unit`, `parse_dynamic :`, `parse_argv :`, `parse_argv_dynamic :`, `parse_and_expand_argv_dynamic :`, `parse_expand : (key * spec * doc) list -> anon_fun -> usage_msg -> unit`. Declared exceptions include `Help of string`, `Bad of string`.

## Control flow
As an `.mli` snapshot, the file is declarative rather than executable: it defines the contract that implementations and consumers must follow. Several exports accept higher-order callbacks, so practical control flow is inverted into user-supplied functions during iteration, folding, or scoped resource handling.

## Dependencies
The file also depends on the OCaml compiler's signature syntax because it is a captured standard-library interface rather than handwritten implementation code. It is version-scoped under `interfaces/5.2`, so downstream consumers should treat it as a compatibility snapshot for that compiler release.

## Integration points
This interface participates in the `stdcompat-current` compatibility layer by pinning one module surface for a specific OCaml release. The `tools/dump_interfaces.sh` script and `interface_dumper` utility are the obvious producers for these snapshots, so regeneration is tool-driven rather than manually maintained.

## Risks
The main risk is semantic drift: this file captures an upstream interface, so accidental edits can silently break cross-version compatibility or mismatch the real runtime implementation.

## Test/build signals
There is no executable logic in this snapshot, so the main validation signal is whether downstream code type-checks against the expected OCaml release. The checked-in location under `interfaces/5.2` is itself a build signal: it implies this signature was dumped for OCaml 5.2 and should match that compiler's view of the module. Repository-local regeneration signals live in `tools/Makefile`, `tools/dump_interfaces.sh`, and `tools/interface_dumper.ml`, which together define how these files are rebuilt and compared.
