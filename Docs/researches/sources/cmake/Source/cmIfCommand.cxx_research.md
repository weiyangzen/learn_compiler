# Research: sources/cmake/Source/cmIfCommand.cxx

## Purpose
Implements CMake’s `if()` command, including deferred block execution for `elseif()`, `else()`, and `endif()` handling.

## Important APIs/Data Structures
- `cmIfCommand` evaluates the initial condition and installs a `cmIfFunctionBlocker`.
- `cmIfFunctionBlocker` subclasses `cmFunctionBlocker` and stores `Args`, `IsBlocking`, `HasRun`, and `ElseSeen`.
- `cmIfCommandError` renders expanded arguments for diagnostics.
- `cmConditionEvaluator` performs condition evaluation and returns both boolean results and message severity.

## Control Flow
`cmIfCommand` expands listfile arguments, evaluates the initial condition, emits any warnings/errors, and pushes a blocker into the `cmMakefile`. The blocker later replays collected nested commands, tracks nested `if` depth, flips state on `else`/`elseif`, reevaluates `elseif` conditions when needed, and executes only the active branch. Return/break/continue/exit signals are propagated back out through `cmExecutionStatus`.

## Dependencies
Depends on parser/runtime infrastructure including `cmFunctionBlocker`, `cmListFileCache`, `cmMakefile`, `cmExecutionStatus`, `cmConditionEvaluator`, `cmDiagnostics`, `cmOutputConverter`, and `cmSystemTools`.

## Integration Points
This is central control-flow machinery for the CMake language. It integrates with tracing, diagnostic backtraces, argument expansion, and the makefile command executor.

## Risks
Branch replay correctness depends on accurate `scopeDepth` tracking. Duplicate `else` or `elseif` after `else` are fatal. Any mismatch between captured `Args` and encountered `endif` arguments could change block matching behavior.

## Test/Build Signals
Strong behavioral signal comes from parsing and language-control-flow tests rather than compilation alone. The file contains multiple fatal-path diagnostics and trace-only branches that are easy to regress.
