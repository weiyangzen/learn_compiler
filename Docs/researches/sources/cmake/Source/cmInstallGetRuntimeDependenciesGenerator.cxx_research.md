# Research: sources/cmake/Source/cmInstallGetRuntimeDependenciesGenerator.cxx

## Purpose
Implements the generator that emits `file(GET_RUNTIME_DEPENDENCIES ...)` script blocks for runtime dependency harvesting during installation.

## Important APIs/Data Structures
- Helper templates `WriteMultiArgument`, `WriteFilesArgument`, and `WriteGenexEvaluatorArgument` serialize optional repeated keyword sections.
- Constructor stores a `cmInstallRuntimeDependencySet`, include/exclude regex and file filters, component names, policy state, `DepsVar`, and `RPathPrefix`, and forces per-config actions.
- `GenerateScript` customizes component gating because runtime libraries and frameworks may use different components.
- `GenerateScriptForConfig` emits the actual `file(GET_RUNTIME_DEPENDENCIES ...)` call and any surrounding `block(SCOPE_FOR POLICIES)` for `CMP0207`.

## Control Flow
At generation time the class writes an `if()` combining library/framework component tests, then emits config-specific dependency-harvest logic. For each config it serializes executable/library/module inputs from the runtime dependency set, optional bundle executable, evaluated filter arguments, and strict post-exclude files gathered dynamically from dependency-closure expansion on the registered items. When `CMP0207` is not `WARN`, it wraps the script in a policy block. On Apple with install-name-tool available and install RPATH enabled, it also emits `RPATH_PREFIX`.

## Dependencies
Depends on `cmInstallRuntimeDependencySet`, `cmGeneratorExpression`, `cmLocalGenerator`, `cmMakefile`, `cmOutputConverter`, `cmPolicies`, `cmScriptGenerator`, and `cmDiagnosticContext`.

## Integration Points
Created by `cmInstallCommand.cxx` when runtime dependency installation is requested. Its output feeds subsequent dependency-set install generators that consume the resolved dependency variable.

## Risks
The emitted script is highly sensitive to policy state and platform behavior. Incorrect serialization of include/exclude filters or dependency inputs can silently change which runtime libraries are installed.

## Test/Build Signals
High-value tests include policy `CMP0207` modes, Apple `RPATH_PREFIX` behavior, mixed component gating, and correct propagation of strict post-exclude files from dependency closures.
