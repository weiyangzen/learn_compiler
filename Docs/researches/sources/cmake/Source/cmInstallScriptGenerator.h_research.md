# Research: sources/cmake/Source/cmInstallScriptGenerator.h

## Purpose
Declares the install generator that emits script-based install actions, either as literal code blocks or includes of external script files.

## Important APIs/Data Structures
- Constructor parameters identify the script text, whether it is code, component scoping, `EXCLUDE_FROM_ALL`, and all-components behavior.
- `Compute`, `GetScript`, `GenerateScriptActions`, `GenerateScriptForConfig`, and `AddScriptInstallRule` define the generation lifecycle.
- Stored state is `Script`, `Code`, `LocalGenerator`, and `AllowGenex`.

## Control Flow
The class is configured once, then participates in the standard `cmInstallGenerator` lifecycle. `GenerateScriptActions` can either defer to the base class for per-config branching or directly emit a single rule.

## Dependencies
Depends on `cmInstallGenerator`, `cmListFileCache`, and forward-declares `cmLocalGenerator`.

## Integration Points
This declaration sits at the boundary between parsed `install(CODE|SCRIPT ...)` statements and install script generation. It relies on the base install generator for shared component/config handling.

## Risks
The header makes generator-expression support look unconditional, but the implementation ties it to policy and to `ActionsPerConfig`. Callers should not assume `GetScript` always evaluates genex.

## Test/Build Signals
Coverage should verify `IsCode()`, component scoping inherited from the base, and the policy-driven decision to emit per-config branches.
