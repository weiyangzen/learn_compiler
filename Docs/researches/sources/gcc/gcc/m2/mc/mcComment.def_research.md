# Research: sources/gcc/gcc/m2/mc/mcComment.def

## Purpose
mcComment.def provides a module to remember the comments. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `initComment`, `addText`, `getContent`, `getCommentCharStar`, `setProcedureComment`, `getProcedureComment`, `getAfterStatementComment`, `getInbodyStatementComment`, `isProcedureComment`, `isBodyComment`. Key data-shape declarations include `commentDesc ;`.

## Control Flow
Comment handling is stateful. Clients create a descriptor when the lexer sees a comment start, append text fragments, classify the accumulated block, and later retrieve whichever view is relevant to parsing or pretty-printing.

## Dependencies
Modula-2 imports tie it to `SYSTEM: ADDRESS`, `DynamicStrings: String`, `nameKey: Name`. The closest companion interface/implementation is `sources/gcc/gcc/m2/mc-boot/GmcComment.h`.

## Integration Points
It participates in the compiler's naming and scope model, which other parser and code-generation modules rely on for stable identifiers. It sits on the lexical front end boundary, where tokens, comments, and source positions are captured before later semantic passes.

## Risks
Comment classification is heuristic and position-sensitive, which can misattach documentation or body comments if lexer state drifts.

## Test/Build Signals
There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface.
