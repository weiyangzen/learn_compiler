# Research: sources/gcc/gcc/m2/mc/mcReserved.h

## Purpose
mcReserved.h provides a C version of the Modula-2 tokens. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Key data-shape declarations include `typedef enum mcReserved_toktype {`.

## Control Flow
The header does not execute logic by itself. Its control-flow role is to define the callable surface and data types that other bootstrap translation units follow at runtime.

## Dependencies
The file has no explicit local imports beyond standard generated boilerplate.

## Integration Points
It sits on the lexical front end boundary, where tokens, comments, and source positions are captured before later semantic passes.

## Risks
Token enum drift would desynchronize the lexer, parser passes, and any generated header mirrors that depend on stable token numbering.

## Test/Build Signals
There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface.
