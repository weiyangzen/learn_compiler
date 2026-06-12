# Research: sources/coccinelle/popl09/flag_popl.mli

## Purpose
Publishes the mutable configuration knobs used by the `popl09` translator.

## Important APIs/Data Structures
Exports `val mark_all : bool ref` and `val keep_all_wits : bool ref`.

## Control Flow
No logic is included. The interface exposes mutable shared state for other modules to read or write.

## Dependencies
No external type dependencies.

## Integration Points
Allows configuration code and `popltoctl` to coordinate witness-generation behavior.

## Risks
The interface offers raw mutable refs with no encapsulation, so any caller can change global semantics.

## Test/Build Signals
Compilation is the direct signal. Runtime tests need to confirm flag changes propagate as intended.
