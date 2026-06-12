# Research: sources/cmake/Source/cmReturnCommand.cxx

## Purpose
Implements the `return()` CMake command, including policy-controlled argument validation for the `PROPAGATE` form.

## Important APIs/data structures
The sole API is `cmReturnCommand`. It depends on `cmExecutionStatus::SetReturnInvoked` to signal the interpreter and uses policy constant `cmPolicies::CMP0140`.

## Control flow
If arguments are present, the command first checks `CMP0140`. Under `WARN`, it emits a policy warning and falls through to old behavior; under `OLD`, it ignores arguments completely; under newer behavior, it requires the first token to be `PROPAGATE` and forwards the remaining arguments to `SetReturnInvoked`. With no arguments, it simply marks return as invoked.

## Dependencies
Uses `cmMakefile` for policy lookup and warning emission, `cmStringAlgorithms` for message composition, and `cmSystemTools::SetFatalErrorOccurred` for hard error propagation.

## Integration points
This command affects control flow in the CMake language interpreter by unwinding from a directory or function scope and optionally propagating variables upward.

## Risks
Behavior changes materially with `CMP0140`, so callers may observe silent argument ignoring in old policy modes and hard failures in new mode. The unsupported-argument path both sets an error and flips the global fatal-error flag.

## Test/build signals
The implementation contains explicit policy branching, so regression coverage needs to include old, warn, and new policy modes as well as `PROPAGATE` parsing.
