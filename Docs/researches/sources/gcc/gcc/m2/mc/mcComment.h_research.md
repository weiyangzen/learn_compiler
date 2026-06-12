# Research: sources/gcc/gcc/m2/mc/mcComment.h

## Purpose
mcComment interface to comment module. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
The file exposes only a small declaration surface, with behavior delegated to companion implementation units.

## Control Flow
The header does not execute logic by itself. Its control-flow role is to define the callable surface and data types that other bootstrap translation units follow at runtime.

## Dependencies
C/C++ dependencies are visible through `stdbool.h`.

## Integration Points
It sits on the lexical front end boundary, where tokens, comments, and source positions are captured before later semantic passes.

## Risks
Comment classification is heuristic and position-sensitive, which can misattach documentation or body comments if lexer state drifts.

## Test/Build Signals
There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface. Build sensitivity is visible through headers such as `stdbool.h`.
