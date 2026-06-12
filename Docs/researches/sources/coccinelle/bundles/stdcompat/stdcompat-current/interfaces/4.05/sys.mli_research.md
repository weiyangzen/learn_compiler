# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.05/sys.mli

## Purpose
This file is the OCaml 4.05 stdcompat signature snapshot for `Sys`. Defines operating-system/runtime introspection, process-environment access, and signal/file-system related helpers. The file is interface-only, so its main role in this repository is to preserve the expected type/export contract rather than to expose implementation details.

## Important APIs/Data Structures
- Export surface: 2 type declarations, 47 values, 14 externals, 1 exceptions, and 0 module/module-type declarations.
- Key declared types: `backend_type` and `signal_behavior`.
- Key callable entry points: `argv`, `executable_name`, `getenv_opt`, `interactive`, `os_type`, `backend_type`, `unix`, `win32`, `cygwin`, and `word_size`.
- Exceptions surfaced directly by the interface: `Break`.

## Control Flow
Control flow is environment-facing: query runtime/OS state, inspect argv or environment variables, and invoke process- or signal-related hooks.

## Dependencies
- signature-visible dependencies stay mostly within core builtin/stdlib types. runtime primitives: `caml_sys_file_exists`, `caml_sys_is_directory`, `caml_sys_remove`, `caml_sys_rename`, `caml_sys_getenv`, `caml_sys_system_command`, `caml_sys_chdir`, and `caml_sys_getcwd`. as a stdcompat interface snapshot, downstream code depends on this exact export surface for OCaml-version compatibility.

## Integration Points
Integrates with runtime bootstrap, platform abstraction, signal handling, and environment-dependent feature gates.

## Risks
Platform variance, signal semantics, and direct process-environment dependence make this module a common portability boundary.

## Test/Build Signals
- Interface compatibility is the primary build signal here: consumers and stdcompat implementations must type-check against this exact `Sys` signature for the `4.05` directory.
- Surface metrics for regression spotting: 2 type declarations, 47 values, 14 externals, 1 exceptions, and 0 module/module-type declarations.
- Explicit compatibility cues in the file: externals present, no deprecation attributes in this snapshot, and no nested functor/module abstractions exposed.
