# Research: sources/cmake/Source/cmFunctionBlocker.cxx

## Purpose
Implements the generic logical-block capture mechanism used by commands like `foreach()` and `function()` to defer execution until their matching end command is reached.

## Important APIs/Data Structures
- `cmFunctionBlocker::IsFunctionBlocked` is the core state machine.
- Internal state is stored in `Functions`, `StartingContext`, and `ScopeDepth`.
- Virtual hooks `StartCommandName`, `EndCommandName`, `ArgumentsMatch`, `EndCommandSupportsArguments`, and `Replay` are implemented by subclasses.

## Control Flow
- Every encountered list-file function is passed through `IsFunctionBlocked`.
- Seeing another start command increments `ScopeDepth`, enabling nested logical blocks of the same type.
- Seeing the matching end command decrements `ScopeDepth`; when it reaches zero, the blocker removes itself from the makefile, validates closing arguments, replays the captured body, and emits trace output for the closing command if tracing is enabled.
- Any non-closing function, or nested block content before the final close, is appended to `Functions` for later replay.

## Dependencies
- Uses `cmExecutionStatus`, `cmMakefile`, `cmDiagnostics`, and `cmake` tracing support.
- Relies on `cmListFileFunction` and `cmListFileContext` to preserve source locations and command bodies.

## Integration Points
- Provides shared infrastructure for multiple block commands, avoiding duplicated nesting and replay logic.
- Hooks into `cmMakefile::RemoveFunctionBlocker`, backtrace generation, diagnostics, and command tracing.

## Risks
- Incorrect scope-depth handling would break nested blocks or replay the wrong command range.
- Argument-mismatch diagnostics depend on subclass behavior; inconsistent implementations could let malformed end commands pass silently.
- Replay occurs after blocker removal, so replay failures must not assume the blocker is still installed.

## Test/Build Signals
- Tests should cover nested blocks, mismatched end-command arguments, end commands that forbid arguments, and trace output behavior.
- Build risk is low but touches central configure-time control flow.
