# Research: sources/coccinelle/tools/spgen/source/spgen_interactive.mli

## Purpose
Declares the single entry point for interactive `spgen` user-input collection.

## Important APIs/Data Structures
- `interact : rule_names:string list -> config_name:string -> User_input.t`

## Control Flow
The signature documents that interactive mode requires the discovered patch-rule names and a suggested config filename for persistence.

## Dependencies
Depends on `User_input.t`.

## Integration Points
Imported only by the top-level `spgen` driver.

## Risks
Because the interface exposes only one coarse-grained function, alternate UIs must either reuse this terminal flow wholesale or replace it entirely.

## Test/Build Signals
Compilation and successful manual runs are the practical signals.
