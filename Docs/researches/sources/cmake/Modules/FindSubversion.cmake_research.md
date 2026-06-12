# Research: sources/cmake/Modules/FindSubversion.cmake

## Purpose
This module finds the `svn` executable and turns it into both a package result and a small API for querying Subversion working copies during configure time. Its main role is build metadata extraction rather than link dependency discovery.

## Important APIs/Data Structures
- `Subversion_SVN_EXECUTABLE`, `Subversion_FOUND`, `Subversion_VERSION`, and deprecated compatibility variables.
- `Subversion_WC_INFO(dir prefix [IGNORE_SVN_FAILURE])` macro, which populates `${prefix}_WC_*` variables by parsing `svn info`.
- `Subversion_WC_LOG(dir prefix)` macro, which captures `${prefix}_LAST_CHANGED_LOG` from `svn log -r BASE`.
- `find_package_handle_standard_args(Subversion ...)` as the final success gate.

## Control Flow
The module first locates `svn` with `find_program`, then runs `svn --version` under `LC_ALL=C` so the output format is stable for regex parsing. If version detection fails with the Xcode-specific removal message, it explicitly forces the executable back to `NOTFOUND`. When `svn` is usable, it defines the two helper macros; each macro runs `execute_process`, parses stdout with regular expressions, and emits `SEND_ERROR` unless failure suppression was requested. Final package status is derived from `Subversion_SVN_EXECUTABLE` and the parsed version.

## Dependencies
- Built-in CMake commands: `find_program`, `execute_process`, `cmake_parse_arguments`, `string`, `message`.
- `FindPackageHandleStandardArgs`.
- An external `svn` client available on the host.

## Integration Points
Projects call `find_package(Subversion)` and then invoke the provided macros to stamp revisions, URLs, authors, or changelog text into generated files, compile definitions, or packaging metadata.

## Risks
The module depends on parsing human-readable CLI output, so locale forcing is essential. `Subversion_WC_LOG` can block or fail because it may require network access or certificate acceptance. Macro outputs are untyped global variables, which can collide if prefixes are reused carelessly.

## Test/Build Signals
Successful detection requires `svn --version` exit code `0`. Working-copy probes succeed only if `svn info` or `svn log` return `0`. Build-time diagnostics are exposed through `SEND_ERROR`, and the package success path is centralized in `find_package_handle_standard_args`.
