# Research: sources/cmake/Source/cmIncludeCommand.cxx

## Purpose
Implements CMake’s `include()` command, including module resolution, policy/diagnostic scoping, optional includes, result variables, and stack unwinding checks.

## Important APIs/Data Structures
- `cmIncludeCommand` is the sole entry point.
- A static `DeprecatedModules` map ties specific built-in modules to deprecation policies such as `CMP0167` and `CMP0148`.
- Uses `cm::PolicyScope` and `cm::DiagnosticScope` enums to control how included files affect state.

## Control Flow
The command validates arity and rejects invocation during an existing unwind. It parses modifiers (`OPTIONAL`, `RESULT_VARIABLE`, `NO_POLICY_SCOPE`, `NO_DIAGNOSTIC_SCOPE`), resolves module names to `.cmake` files via `GetModulesFile`, applies deprecation-policy checks for system modules, normalizes to an absolute path, rejects exported-target files, and checks for missing files/directories. It then calls `ReadDependentFile`, records the result variable, and handles post-include unwind semantics, including rejecting invalid unwind contexts and converting valid ones into `return` behavior.

## Dependencies
Depends on `cmMakefile`, `cmGlobalGenerator`, `cmPolicies`, `cmStateSnapshot`, `cmStateTypes`, `cmDiagnostics`, `cmSystemTools`, and `cmMessageType`.

## Integration Points
This command is a core language feature. It interfaces with module search paths, policy warnings, makefile definitions, exported-target protections, and the state snapshot unwind mechanism.

## Risks
Behavior changes materially with policy state and with whether a name resolves as a built-in module. The unwind validation is subtle and can break control flow if the state machine changes.

## Test/Build Signals
Strong runtime signal comes from module lookup, optional include, deprecated-module, and unwind tests. Compilation alone does not validate the path-resolution and policy branches.
