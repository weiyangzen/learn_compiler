# Research: sources/cmake/Source/cmBlockCommand.cxx

## Purpose
Implements `block()` and the replay machinery that pairs it with `endblock()`. It creates temporary variable/policy/diagnostic scopes and replays collected commands later through a `cmFunctionBlocker`.

## Important APIs/Data Structures
- Primary entry point is `cmBlockCommand`.
- Exposes or references `ScopeType`.
- Exposes or references `BlockScopePushPop`.
- Exposes or references `cmBlockFunctionBlocker`.
- Exposes or references `cmBlockFunctionBlocker::cmBlockFunctionBlocker`.
- Exposes or references `cmBlockFunctionBlocker::~cmBlockFunctionBlocker`.

## Control Flow
The command parses `SCOPE_FOR` and `PROPAGATE` with `cmArgumentParser`, translates scope keywords into an enum set, validates propagation rules, and installs a custom function blocker. The blocker owns RAII push/pop helpers, captures enclosed commands, replays them one-by-one with fresh `cmExecutionStatus` objects, and forwards break/continue/return/exit signals back to the outer status while raising propagated variables on destruction.

## Dependencies
- Includes `cmBlockCommand.h`.
- Includes `cstdint`.
- Includes `utility`.
- Includes `cm/memory`.
- Includes `cm/optional`.
- Includes `cm/string_view`.
- Includes `cmext/enum_set`.
- Includes `cmext/string_view`.

## Integration Points
Integrated into CMake's command-dispatch layer; it is called with parsed argument vectors and an active `cmExecutionStatus`. Most effects are recorded on the current `cmMakefile` or on logical target/test objects reachable from it. The listed companion file `sources/cmake/Source/cmBlockCommand.h` is the closest local implementation/declaration partner.

## Risks
This file interposes on language execution, so scope leaks or incorrect replay of control-flow signals are high-impact failures. Its behavior also spans variables, policies, and diagnostics, which increases the chance of subtle state-restoration bugs.

## Test/Build Signals
Compiled from `sources/cmake/Source/cmBlockCommand.cxx` with about 212 source lines. No file-local tests or build rules are defined here; the main signals are its direct includes and whether it is header-only or implementation code.
