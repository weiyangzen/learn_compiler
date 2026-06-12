# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/IO.mli

## Purpose
Publishes the small I/O helper API used throughout Menhir.

## Important APIs/data structures
Exports lifecycle helpers (`try_finally`, `moving_away`, `with_file`) and data readers (`exhaust`, `invoke`, `read_whole_file`).

## Control flow
The interface itself is declarative, but it documents the intended sequencing for temporary-file and subprocess handling.

## Dependencies
Depends on OCaml channel types only.

## Integration points
Consumers can rely on these utilities instead of open-coding cleanup and full-file reads.

## Risks
The signature cannot express command-safety or memory-use caveats, so those remain implementation concerns.

## Test/build signals
Successful compilation and downstream tool behavior are the practical validation.
