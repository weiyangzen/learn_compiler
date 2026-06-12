# Research: sources/ccache/src/ccache/util/environment.cpp

## Purpose
Implements environment-variable expansion and path-oriented environment access helpers.

## Important APIs/data structures
Implements `expand_environment_variables`, `getenv_path`, `getenv_path_list`, `setenv`, and `unsetenv`, plus Windows-only helper `wide_getenv`.

## Control flow
`expand_environment_variables` scans the input string for `$VAR`, `${VAR}`, and `$$`, substitutes from the current process environment, and reports syntax or missing-variable errors via `tl::expected`. Path getters return either a single path or a list split on `;` for Windows and `:` on other platforms. Set/unset helpers delegate to the platform’s environment APIs, leaking strings intentionally on legacy `putenv` paths where required.

## Dependencies
Depends on string utilities, filesystem paths, formatting helpers, and Win32 compatibility helpers.

## Integration points
Remote-storage helper discovery and config parsing can use these functions for PATH handling and variable expansion. The functions are general-purpose utilities for any environment-aware subsystem.

## Risks
`expand_environment_variables` treats missing variables as hard errors, which is strict but may surprise callers expecting shell-like empty substitutions. The non-`setenv` fallback intentionally leaks memory into the process environment, which is conventional but worth remembering in long-lived processes.

## Test/build signals
The platform split and detailed parsing behavior suggest targeted utility tests are appropriate. Strict error strings make the API suitable for surfacing diagnostics to users.
