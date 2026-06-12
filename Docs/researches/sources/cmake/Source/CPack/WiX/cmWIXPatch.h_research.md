# Research: sources/cmake/Source/CPack/WiX/cmWIXPatch.h

## Purpose
Declares the patch manager that stores and applies parsed WiX XML fragments by id.

## Important APIs/Data Structures
- Public API: `LoadFragments()`, `ApplyFragment()`, `CheckForUnappliedFragments()`.
- Private helpers recursively replay parsed element trees.
- Owns a `cmWIXPatchParser::fragment_map_t`.

## Control Flow
The header exposes a lifecycle of load once, apply opportunistically during source generation, then verify nothing remained unused.

## Dependencies
Depends on parsed patch-node definitions and the base WiX source writer.

## Integration Points
Owned by `cmCPackWIXGenerator` and shared across all WiX fragment writers.

## Risks
The API has no partial-match semantics or namespace awareness beyond raw XML replay, so patch correctness is tightly coupled to emitted ids and caller timing.

## Test/Build Signals
Compile-time contract for WiX patching; runtime verification should exercise id matching and unapplied-fragment detection.
