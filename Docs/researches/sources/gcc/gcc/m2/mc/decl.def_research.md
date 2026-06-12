# Research: sources/gcc/gcc/m2/mc/decl.def

## Purpose
decl.def declaration nodes used to create the AST. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `getDeclaredMod`, `getDeclaredDef`, `getFirstUsed`, `isDef`, `isImp`, `isImpOrModule`, `isVisited`, `unsetVisited`, `setVisited`, `setEnumsComplete`. Key data-shape declarations include `node ; isNodeF = PROCEDURE (node) : BOOLEAN ;`.

## Control Flow
This interface describes the AST and symbol-management backbone for the compiler. Runtime behavior is dominated by scope entry/leave operations, node constructors, lookup routines, and later traversals performed by parser and code-generation passes.

## Dependencies
Modula-2 imports tie it to `nameKey: Name`, `symbolKey: performOperation`, `mcReserved: toktype`, `mcComment: commentDesc`. The closest companion interface/implementation is `sources/gcc/gcc/m2/mc-boot/Gdecl.h`.

## Integration Points
It participates in the compiler's naming and scope model, which other parser and code-generation modules rely on for stable identifiers. It exposes contracts that parser-state and AST-building modules use to preserve token semantics and comment metadata across passes.

## Risks
This interface fans out into most semantic passes, so changes to node constructors or scope contracts can trigger broad behavioral regressions.

## Test/Build Signals
There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface.
