# Research: sources/cmake/Source/cmForEachCommand.cxx

## Purpose
Implements CMake's `foreach()` block command, including item iteration, `RANGE`, `IN LISTS`, `IN ITEMS`, `IN ZIP_LISTS`, nested loop blocking, variable restoration, and control-flow propagation for `break()`, `continue()`, `return()`, and exit codes.

## Important APIs/Data Structures
- `cmForEachFunctionBlocker` derives from `cmFunctionBlocker` and owns the recorded block body plus iteration metadata.
- `Replay`, `ReplayItems`, `ReplayZipLists`, and `invoke` perform deferred execution of the blocked body.
- `HandleInMode` parses the `IN` forms and populates the blocker's `Args`.
- `TryParseInteger` validates numeric `RANGE` arguments.

## Control Flow
- `cmForEachCommand` validates arguments, detects whether `IN` syntax is used, and otherwise falls back to the classic list or `RANGE` form.
- At parse time it creates a `cmForEachFunctionBlocker`, which pushes a loop block into `cmMakefile` and captures all intervening `cmListFileFunction` nodes until `endforeach`.
- On replay, single-variable loops store the prior variable definition, assign each iteration value, execute the recorded commands, and restore the prior value depending on control-flow and fatal-error state.
- `ZIP_LISTS` expands each named list, synthesizes iteration variable names when only one name was given, walks all lists in lockstep up to the longest length, and undefines variables for exhausted lists.
- `invoke` executes each captured command in a fresh `cmExecutionStatus`, forwarding `return`, `break`, `continue`, fatal-error, and exit-code signals back to the outer status.

## Dependencies
- Uses `cmFunctionBlocker`, `cmExecutionStatus`, `cmMakefile`, `cmList`, `cmPolicies`, `cmSystemTools`, and message/diagnostic helpers.
- Depends on policy CMP0124 to decide how loop-variable restoration interacts with normal definitions.

## Integration Points
- Provides the implementation behind the `foreach()` command family.
- Shares the generic block-capture mechanism with `function()` and other logical block commands through `cmFunctionBlocker`.
- Integrates with loop control commands by pushing/popping loop-block state on `cmMakefile`.

## Risks
- Replay semantics are subtle: variable restoration depends on policy, control-flow flags, and whether a fatal error occurred mid-loop.
- `ZIP_LISTS` has multiple argument shapes and synthesized variable names, which makes parsing and restoration easy to break.
- `RANGE` iteration count and step validation must avoid overflow or off-by-one errors when negative steps are used.

## Test/Build Signals
- Strong tests should cover nested loops, `break`/`continue`/`return`, CMP0124 variable scoping, mismatched `endforeach` arguments, `ZIP_LISTS` length mismatches, and invalid `RANGE` integers.
- Build-time complexity is moderate but platform sensitivity is low.
