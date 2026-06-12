# Research: sources/cmake/Source/cmInstallScriptGenerator.cxx

## Purpose
Implements install-time execution of either inline CMake code or included CMake script files, with optional generator-expression expansion gated by policy `CMP0087`.

## Important APIs/Data Structures
- Constructor stores the raw script/code string and detects whether generator expressions are present.
- `Compute(cmLocalGenerator*)` records the local generator and decides whether generator-expression evaluation is allowed.
- `GetScript(config)` evaluates the stored script only when both per-config actions and `CMP0087 NEW` are active.
- `AddScriptInstallRule(...)` emits either literal code or an `include(...)` statement.

## Control Flow
Construction marks `ActionsPerConfig` when the script contains generator expressions. During `Compute`, policy `CMP0087` is checked: `WARN` emits a warning and behaves like `OLD`, while `NEW` enables evaluation. Generation then splits: if genex evaluation is allowed, it uses the base class's per-config action machinery; otherwise it writes the original script text once without evaluation.

## Dependencies
Depends on `cmInstallGenerator`, `cmGeneratorExpression`, `cmLocalGenerator`, `cmPolicies`, `cmScriptGenerator`, and `cmDiagnosticContext`.

## Integration Points
This generator is used by install commands that accept `SCRIPT` or `CODE`. It integrates with `cmInstallGenerator` for component/all-components gating and with policy handling from the local generator.

## Risks
Generator expressions embedded in install code are silently inert under old policy behavior. The distinction between inline code and include-file execution is purely the `Code` flag, so callers must set it correctly.

## Test/Build Signals
Key signals are `ActionsPerConfig` toggling, `CMP0087` warning/new behavior, install-prefix substitution through `ReplaceInstallPrefix`, and `include("...")` vs raw-code emission.
