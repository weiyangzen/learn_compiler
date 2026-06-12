# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/InspectionTableFormat.ml

## Purpose
Defines the extra table payload emitted when Menhir's `--inspection` mode is enabled.

## Important APIs/data structures
The `TABLES` module type extends `IncrementalEngine.SYMBOLS` and adds symbol decoders plus packed/linearized tables: `rhs`, `lr0_core`, `lr0_items`, `lr0_incoming`, `nullable`, and `first`.

## Control flow
There is no runtime algorithm here. The file documents how generated tables should be structured so `InspectionTableInterpreter.Make` can decode them.

## Dependencies
Depends on `IncrementalEngine.SYMBOLS` and `PackedIntArray.t`.

## Integration points
Generated parsers in `--table --inspection` mode must satisfy this signature. `InspectionTableInterpreter.ml` is the primary consumer.

## Risks
This is a format contract: any mismatch between generator encoding and interpreter decoding will corrupt inspection behavior in subtle ways.

## Test/build signals
The strongest signal is successful interpretation by `InspectionTableInterpreter`, especially for `rhs`, LR(0) core/item decoding, nullable sets, and FIRST tables.
