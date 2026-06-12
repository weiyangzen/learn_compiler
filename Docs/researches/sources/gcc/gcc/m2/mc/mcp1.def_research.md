# Research: sources/gcc/gcc/m2/mc/mcp1.def

## Purpose
mcp1.def provides an interface to the pass 1 parser. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `CompilationUnit`.

## Control Flow
The definition module exposes one pass-level parse routine. The surrounding compiler orchestrator decides when this pass runs and whether later passes can continue based on the returned boolean.

## Dependencies
The closest companion interface/implementation is `sources/gcc/gcc/m2/mc-boot/Gmcp1.h`.

## Integration Points
It integrates as one parser pass inside the `mcComp`-managed multi-pass compiler.

## Risks
Because the interface only reports a boolean parse result, downstream callers must pair it with external diagnostics to preserve failure context.

## Test/Build Signals
There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface.
