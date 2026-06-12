# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/IO.ml

## Purpose
Collects file and process I/O helpers used by the generator and related tooling.

## Important APIs/data structures
Core helpers are `try_finally`, `moving_away`, `with_file`, `exhaust`, `invoke`, and `read_whole_file`. There are no custom data structures beyond buffers and channels.

## Control flow
`try_finally` centralizes cleanup semantics. `moving_away` temporarily renames an existing file around an action. `with_file` ensures a generated file is removed after an action. `exhaust` loops until EOF, accumulating bytes in a `Buffer`. `invoke` runs an external command, reads stdout in text mode, and returns `Some output` only for exit code 0. `read_whole_file` reads the complete file in text mode to preserve line-ending normalization expectations.

## Dependencies
Uses `Stdcompat`, `Sys`, `Unix`, `Bytes`, and standard channel functions.

## Integration points
This is infrastructure for generator stages that need to inspect source files, call subprocesses, or stage temporary files safely.

## Risks
`try_finally` does not preserve exceptions from the cleanup handler if both action and handler fail; the action exception wins only if the handler returns normally. `invoke` ignores stderr and shell-escaping concerns because it accepts a raw command string. `read_whole_file` loads whole files into memory.

## Test/build signals
These helpers are exercised indirectly by build and generation workflows. Failures would surface as missing cleanup, wrong file contents, or subprocess integration errors.
