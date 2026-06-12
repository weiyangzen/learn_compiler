# Research: sources/gcc/gcc/m2/mc/mcReserved.def

## Purpose
mcReserved.def defines the toktype. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Key data-shape declarations include `toktype = (eoftok, plustok, minustok, timestok, dividetok, becomestok, ambersandtok, periodtok, commatok, semicolontok, `.

## Control Flow
This file is almost entirely declarative. Its token and reserved-word definitions shape parser branches elsewhere rather than containing direct runtime logic here.

## Dependencies
The closest companion interface/implementation is `sources/gcc/gcc/m2/mc-boot/GmcReserved.h`.

## Integration Points
It sits on the lexical front end boundary, where tokens, comments, and source positions are captured before later semantic passes.

## Risks
Token enum drift would desynchronize the lexer, parser passes, and any generated header mirrors that depend on stable token numbering.

## Test/Build Signals
There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface.
