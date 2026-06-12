# Research: sources/coccinelle/flag_cocci.mli

## Purpose
This interface publishes the main Coccinelle runtime display and output flags for use across the CLI and engine subsystems.

## Important APIs/Data Structures
- Exported refs for display, diff, CTL printing, timeout, in-place editing, selection-only mode, and typedef caching behavior.

## Control Flow
The signature defines a shared mutable-state surface rather than encapsulated APIs. Consumers read or write refs directly.

## Dependencies
The interface is standalone and simple.

## Integration Points
`enter.ml` is the main writer through option parsing, while printers, diff generation, and execution paths are the primary readers.

## Risks
The ref-based contract is easy to use but difficult to scope or reason about in repeated or concurrent runs.

## Test/Build Signals
Coverage comes from exercising corresponding CLI flags and observing output changes.
