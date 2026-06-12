# Research: sources/cmake/Source/cmCMakePolicyCommand.cxx

## Purpose
This file implements `cmake_policy(...)`, covering policy setting, querying, stack push/pop, version negotiation, warning lookup, and explicit warning emission.

## Important APIs/data structures
- Top-level dispatcher: `cmCMakePolicyCommand(...)`.
- Mode handlers: `HandleSetMode`, `HandleGetMode`, `HandleVersionMode`, `HandleGetWarningMode`, `HandleIssueWarningMode`.
- External policy APIs: `cmPolicies::GetPolicyID`, `cmPolicies::PolicyStatus`, `cmPolicies::GetPolicyWarning`.
- `cmExecutionStatus` and `cmMakefile` provide mutation and warning emission.

## Control flow
- `cmCMakePolicyCommand(...)` inspects `args[0]` and routes to `SET`, `GET`, `PUSH`, `POP`, `VERSION`, `GET_WARNING`, or `ISSUE_WARNING`.
- `SET` parses `OLD` vs `NEW` and forwards to `cmMakefile::SetPolicy`.
- `GET` optionally supports the internal `PARENT_SCOPE` mode, resolves the policy id, then writes `OLD`, `NEW`, or empty string based on `cmPolicies::PolicyStatus`.
- `PUSH` and `POP` are thin stack operations on `cmMakefile`.
- `VERSION` parses `<min>` or `<min>...<max>` syntax and forwards to `SetPolicyVersion`.
- `ISSUE_WARNING` parses optional `PRE` and `POST` fragments and passes them to `IssuePolicyWarning`.

## Dependencies
- `cmArgumentParser` is only used for `ISSUE_WARNING` keyword parsing.
- `cmPolicies`, `cmMakefile`, `cmExecutionStatus`, `cmRange`, and `cmStringAlgorithms` provide the policy and scripting substrate.

## Integration points
- The command is a thin facade over `cmMakefile` policy state and the global `cmPolicies` registry.
- `PARENT_SCOPE` is explicitly called out as an internal-only extension, showing that this command is used by both user scripts and internal CMake flows.

## Risks
- Policy ids are resolved dynamically from strings, so typo handling and version skew are user-visible failure paths.
- `VERSION` parsing has a compact but fragile split around `...`; malformed range strings are rejected early.
- Warning behavior depends on `cmMakefile` policy machinery, so changes there can alter this command without local edits.

## Test/build signals
- The file is small enough that compile-time coverage is straightforward; most real validation is behavioral through command-level tests around policy state transitions.
- Distinct string outputs (`OLD`, `NEW`, empty) and warning emission paths provide clear observable signals for regression tests.
