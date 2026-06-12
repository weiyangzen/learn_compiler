# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/resizableArray.mli

## Purpose
This interface defines the mutable resizable-array abstraction used by Menhir utilities and analyses.

## Important APIs/Data Structures
- Abstract `type 'a t`
- Constructors `make` and `make_`
- Size and mutation API: `length`, `resize`, `get`, `set`, `push`, `pop`, `default`
- Documentation distinguishes logical length from physical capacity and explains the roles of `default` and `init`.

## Control Flow
- Interface-only file. Its contracts specify when resizing initializes or discards elements and when operations require nonempty arrays or in-bounds indices.

## Dependencies
- Generic over element type; no Menhir-specific types appear in the signature.
- Intended for broad internal reuse.

## Integration Points
- Callers can grow arrays incrementally without committing to a specific initialization strategy.
- Abstract representation prevents external mutation of capacity or storage layout.

## Risks
- API comments describe behavior clearly, but exceptions/bounds failures are not expressed in the type system.
- Consumers must understand that `resize` may allocate and call `init` on a range of indices.

## Test/Build Signals
- Detailed comments act as a behavioral specification.
- Abstract type boundary makes the implementation swappable so long as these operational guarantees hold.
