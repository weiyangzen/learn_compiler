# Research: sources/coccinelle/globals/iteration.mli

## Purpose
This interface exposes the global iteration state used to coordinate multi-pass semantic patch execution.

## Important APIs/Data Structures
- Public state refs for initialization and parsed virtual rule context.
- `pending_info` type and functions to add, fetch, and clear pending instances.
- `reset : unit -> unit` for test or embedding cleanup.

## Control Flow
The interface makes explicit that pending work is treated as a queue of file sets plus virtual rule context. It also separates parsed virtual state from pending execution state.

## Dependencies
It is a pure state-management surface with lightweight types.

## Integration Points
The main driver uses this contract to restart processing when later rules trigger new work.

## Risks
The queue semantics are not obvious from the type alone, so callers need to know how file-level and directory-level pending instances are prioritized.

## Test/Build Signals
This interface is validated indirectly by iterative engine workflows and directly by any tests that verify reset/cleanup behavior.
