# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/5.2/format.mli

## Purpose
This file records pretty-printing boxes, tag handling, synchronized formatters, and printers for container types. Within `stdcompat-current`, it acts as a compatibility snapshot rather than an implementation file, letting the bundle preserve the OCaml 5.2 module surface for consumers that need version-aware standard-library access.

## Important APIs/data structures
Exported types include `formatter`, `geometry = {`, `stag = ..`, `tag = string`. Representative value bindings are `pp_open_box : formatter -> int -> unit`, `open_box : int -> unit`, `pp_close_box : formatter -> unit -> unit`, `close_box : unit -> unit`, `pp_open_hbox : formatter -> unit -> unit`, `open_hbox : unit -> unit`.

## Control flow
As an `.mli` snapshot, the file is declarative rather than executable: it defines the contract that implementations and consumers must follow. Several exports accept higher-order callbacks, so practical control flow is inverted into user-supplied functions during iteration, folding, or scoped resource handling. Formatting and scanning APIs center control flow around typed format descriptors that steer runtime parsing or pretty-print emission.

## Dependencies
Cross-module type references mention `Seq`, `Buffer`, `Domain`, `Either`. The file also depends on the OCaml compiler's signature syntax because it is a captured standard-library interface rather than handwritten implementation code. It is version-scoped under `interfaces/5.2`, so downstream consumers should treat it as a compatibility snapshot for that compiler release.

## Integration points
This interface participates in the `stdcompat-current` compatibility layer by pinning one module surface for a specific OCaml release. The `tools/dump_interfaces.sh` script and `interface_dumper` utility are the obvious producers for these snapshots, so regeneration is tool-driven rather than manually maintained. The public types intentionally line up with OCaml runtime I/O primitives, which keeps call sites source-compatible with upstream standard-library code.

## Risks
The main risk is semantic drift: this file captures an upstream interface, so accidental edits can silently break cross-version compatibility or mismatch the real runtime implementation. Several exported concepts are low-level enough that unit tests alone may not surface portability or soundness problems.

## Test/build signals
There is no executable logic in this snapshot, so the main validation signal is whether downstream code type-checks against the expected OCaml release. The checked-in location under `interfaces/5.2` is itself a build signal: it implies this signature was dumped for OCaml 5.2 and should match that compiler's view of the module. Repository-local regeneration signals live in `tools/Makefile`, `tools/dump_interfaces.sh`, and `tools/interface_dumper.ml`, which together define how these files are rebuilt and compared.
