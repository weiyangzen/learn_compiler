# Research: sources/cmake/Source/cmFileCopier.h

## Purpose
`cmFileCopier` declares the shared engine behind CMake's scripted file copy/install operations. It owns argument parsing state, match-rule handling, permission selection, timestamp caching, and the virtual hooks that let `cmFileInstaller` specialize messaging and install behavior.

## Important APIs/Data Structures
- `bool Run(std::vector<std::string> const& args)` is the entry point for executing one copy/install invocation.
- Parsing is stateful through `Parse`, `CheckKeyword`, `CheckValue`, the `Doing*` state machine, and `CurrentMatchRule`.
- Match behavior is modeled by `MatchProperties` and `MatchRule`, which pair regex patterns with `Exclude` and permission overrides.
- File operations are split across `InstallSymlinkChain`, `InstallSymlink`, `InstallFile`, `InstallDirectory`, `Install`, and `ToName`.
- `cmFileTimeCache FileTimes` is a built-in optimization point for change detection.

## Control Flow
The header shows a two-phase workflow: parse arguments into destination/files/rules, then perform installs through `Install`. The operation fan-out depends on file type via the `Type` enum and the `Install*` helpers. Reporting is deliberately virtual, so subclasses can decide how to emit status and how to handle missing sources.

## Dependencies
The contract depends on `cmsys::RegularExpression` for match rules, `mode_t` from `cm_sys_stat.h` for permission bits, `cmFileTimeCache` for timestamp comparisons, and `cmExecutionStatus`/`cmMakefile` for error and build-script integration.

## Integration Points
`cmFileInstaller` is the in-scope derived class that overrides rename/report/install behaviors. The parser and permission helpers are also coupled to CMake script execution through `cmExecutionStatus` and `cmMakefile`.

## Risks
The class is highly stateful: `Doing`, `CurrentMatchRule`, `UseGivenPermissions*`, and destination/file vectors must stay coherent across parsing. Because the implementation is outside this file, the major contract risk is subclass misuse of virtual hooks or inconsistent permission defaults across file versus directory paths.

## Test/Build Signals
There are no direct tests here, but the interface strongly suggests coverage is needed for regex rule precedence, permission parsing, symlink handling, timestamp-based copy elision, and subclass overrides. Build sensitivity is platform-specific because it exposes `mode_t` and file-type handling.
