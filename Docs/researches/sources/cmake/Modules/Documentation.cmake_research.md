# Research: sources/cmake/Modules/Documentation.cmake

## Purpose
This module is a deprecated, VTK-specific documentation hook retained only for compatibility. In modern policy mode it intentionally errors out to discourage use outside the original VTK context.

## Important APIs/Data Structures
The file checks policy `CMP0106`, defines the cache option `BUILD_DOCUMENTATION`, and, if documentation is requested, calls `find_package()` for `UnixCommands`, `Doxygen`, `Gnuplot`, `HTMLHelp`, `Perl`, and `Wget`. It also exposes `DOCUMENTATION_HTML_HELP` and `DOCUMENTATION_HTML_TARZ`.

## Control Flow
Execution first inspects `CMP0106`. If the policy is `NEW`, the module immediately issues `FATAL_ERROR`. If the policy is unset, it emits a warning for non-VTK projects. In the legacy-compatible branch it defines `BUILD_DOCUMENTATION`; if enabled, it probes for the required external tools and sets two additional cache options, but it does not define the full documentation build pipeline in this file.

## Dependencies
The dependencies are all external documentation tools discovered with `find_package()`. The module also depends on project naming conventions to suppress the warning for VTK itself.

## Integration Points
Historically, projects included this module to expose documentation-related options. In the current form its main integration point is policy enforcement: it serves more as a compatibility gate than as an active build system component.

## Risks
The module's behavior changes sharply with `CMP0106`, making it easy for old projects to break when policies are updated. Even in compatible mode the file only checks for tools; the actual documentation build mechanism must exist elsewhere, so consumers may overestimate what including the module provides.

## Test/Build Signals
The primary signals are configuration-time warnings or fatal errors tied to `CMP0106`, plus optional cache entries and successful `find_package()` results when `BUILD_DOCUMENTATION` is enabled.
