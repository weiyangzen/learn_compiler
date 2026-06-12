# Research: sources/cmake/Modules/GetPrerequisites.cmake

## Purpose
This module inspects executables and shared libraries to discover their runtime dependencies. It provides a cross-platform wrapper over platform tools like `ldd`, `otool`, `dumpbin`, and `objdump`, and classifies dependencies as local, embedded, system, or other.

## Important APIs/data structures
- Public-ish functions: `get_prerequisites`, `list_prerequisites`, `list_prerequisites_by_glob`.
- Helper functions: `gp_append_unique`, `is_file_executable`, `gp_item_default_embedded_path`, `gp_resolve_item`, `gp_resolved_file_type`, `gp_file_type`.
- Tool selection state: `gp_tool`, `gp_cmd`, regex variables like `gp_regex`, `gp_regex_error`, `gp_regex_fallback`.
- Classification outputs: dependency type strings `system`, `embedded`, `local`, `other`.

## Control flow
The workflow begins by determining whether a target is suitable for analysis, skipping obvious script files. `get_prerequisites()` selects an analysis tool based on platform and availability, configures parsing regexes for that tool’s output, optionally adjusts environment variables such as `LD_LIBRARY_PATH`, executes the tool, and iterates over each parsed dependency candidate.

For each candidate, the module can resolve loader-relative paths (`@executable_path`, `@loader_path`, `@rpath`), search explicit directories, and classify the resolved file as system/local/embedded. It appends unique entries to the result list and optionally recurses through newly discovered dependencies. Convenience frontends print the discovered dependency set for one file or for a glob of executables.

## Dependencies
- External tools: `file`, `ldd`, `otool`, `dumpbin`, `objdump`, and optionally `grep`, `findstr`, or `cygpath`.
- Platform environment: Windows PATH and system directories, Unix library paths, macOS install names.
- CMake primitives: `execute_process`, `find_program`, `find_file`, regex/string/list handling.

## Integration points
Projects use this module for install-tree bundling, dependency copying, packaging, and diagnostic reporting. It also exposes override hooks such as `gp_item_default_embedded_path_override`, `gp_resolve_item_override`, and `gp_resolved_file_type_override`, allowing higher-level packaging logic to customize resolution and classification.

## Risks
- The module is deeply dependent on external tool output formats, which vary by platform and tool version.
- Runtime dependency resolution is heuristic, especially for embedded/macOS loader paths and Windows DLL discovery.
- Recursive analysis can still miss dependencies hidden behind scripts, delayed loads, or toolchain-specific conventions.

## Test/build signals
Good signals include a successfully found inspection tool, parsed dependency output, and a sorted non-empty prerequisite list. Negative signals include warnings about unresolved items, missing tools, or non-absolute results that may be classified incorrectly. Since this is a utility module, validation usually happens through packaging results or printed diagnostics rather than a dedicated test suite.
