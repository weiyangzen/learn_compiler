# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/patricia.mli

## Purpose
This interface exposes the Patricia-tree implementation as two concrete integer-keyed map modules, one little-endian and one big-endian.

## Important APIs/Data Structures
- `module Little : GMap.S with type key = int`
- `module Big : GMap.S with type key = int`
- The interface deliberately hides the Patricia node representation and endianness internals.

## Control Flow
- There is no executable control flow in the interface; it constrains consumers to the generic `GMap.S` surface.
- Selection between little-endian and big-endian traversal happens at module choice time, not call time.

## Dependencies
- Depends on the external `GMap.S` signature.
- Implicitly depends on the implementation module providing integer-keyed persistent maps.

## Integration Points
- Any Menhir code that wants integer maps can depend on this interface without coupling to Patricia internals.
- Hiding the tree shape allows the implementation to optimize aggressively while preserving the generic map contract.

## Risks
- The interface is intentionally minimal, so consumers cannot access useful implementation-specific features such as the embedded `Domain` set module.
- Behavior differences between `Little` and `Big` are abstracted away; debugging performance or ordering characteristics requires consulting the `.ml`.

## Test/Build Signals
- The narrow signature is a stability signal: callers compile only against `GMap.S`.
- Because the interface hides representation details, most correctness checks must live in the implementation or downstream behavior tests.
