# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/5.2/parsing.mli

## Purpose
This file records parser-engine positions and parser-state inspection hooks. Within `stdcompat-current`, it acts as a compatibility snapshot rather than an implementation file, letting the bundle preserve the OCaml 5.2 module surface for consumers that need version-aware standard-library access.

## Important APIs/data structures
Exported types include `parser_env`, `parse_tables =`. Representative value bindings are `symbol_start : unit -> int`, `symbol_end : unit -> int`, `rhs_start : int -> int`, `rhs_end : int -> int`, `symbol_start_pos : unit -> Lexing.position`, `symbol_end_pos : unit -> Lexing.position`. Declared exceptions include `Parse_error`, `YYexit of Obj.t`.

## Control flow
As an `.mli` snapshot, the file is declarative rather than executable: it defines the contract that implementations and consumers must follow.

## Dependencies
Cross-module type references mention `Lexing`. The file also depends on the OCaml compiler's signature syntax because it is a captured standard-library interface rather than handwritten implementation code. It is version-scoped under `interfaces/5.2`, so downstream consumers should treat it as a compatibility snapshot for that compiler release.

## Integration points
This interface participates in the `stdcompat-current` compatibility layer by pinning one module surface for a specific OCaml release. The `tools/dump_interfaces.sh` script and `interface_dumper` utility are the obvious producers for these snapshots, so regeneration is tool-driven rather than manually maintained.

## Risks
Parser-state access is global/runtime-managed, so misuse can couple clients to generated parser internals. Several exported concepts are low-level enough that unit tests alone may not surface portability or soundness problems.

## Test/build signals
There is no executable logic in this snapshot, so the main validation signal is whether downstream code type-checks against the expected OCaml release. The checked-in location under `interfaces/5.2` is itself a build signal: it implies this signature was dumped for OCaml 5.2 and should match that compiler's view of the module. Repository-local regeneration signals live in `tools/Makefile`, `tools/dump_interfaces.sh`, and `tools/interface_dumper.ml`, which together define how these files are rebuilt and compared.
